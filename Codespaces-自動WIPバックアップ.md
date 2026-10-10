Codespacesには「停止前にフックして止める」仕組みがないため、**作業中の状態(未追跡ファイルも含む)を一定間隔で自動的にWIPブランチへpush**しておき、未pushのまま失う事故を防ぎます。
 
重いライブラリ置き場・ビルド成果物・機密情報は、**gitignore形式の除外ファイル(`autosave.ignore`)で自由に除外**できます。
 
## 仕組み
 
### 全体像
 
```mermaid
flowchart LR
    subgraph CS[Codespaces コンテナ]
        WT[作業ツリー<br/>変更 + 新規ファイル]
        LC[ローカルコミット<br/>未push]
        AS[autosave.sh<br/>5分ごとに実行]
        TI[(一時インデックス<br/>実物とは別ファイル)]
        EX[/autosave.ignore<br/>除外ルール/]
    end
    subgraph GH[GitHub リモート]
        MAIN[作業ブランチ<br/>feature/xxx]
        WIP[wip/feature/xxx<br/>自動バックアップ専用]
    end
 
    WT --> AS
    LC --> AS
    EX -- "core.excludesFile として読込" --> AS
    AS <--> TI
    AS -- "git push --force<br/>(作業ツリー・本物のindexは変更しない)" --> WIP
    MAIN -. "通常のpushとは別枠" .- WIP
```
 
### 除外ルールの適用順
 
`git add -A` は次のルールを合算して「無視するファイル」を決めます。
 
```mermaid
flowchart LR
    A[.gitignore<br/>リポジトリ共通] --> D{未追跡ファイルが<br/>どれかにマッチ?}
    B[.git/info/exclude<br/>ローカル専用] --> D
    C[autosave.ignore<br/>バックアップ専用] --> D
    D -- マッチ --> X[スナップショットに含めない]
    D -- マッチしない --> Y[スナップショットに含める]
```
 
### スナップショットの作り方
 
本物のindex(ステージ状態)には触れず、**一時的なindexファイル**を使ってスナップショットを作ります。
 
```mermaid
flowchart TD
    A[本物のindexを一時ファイルにコピー] --> B["GIT_INDEX_FILE=一時ファイル<br/>git -c core.excludesFile=autosave.ignore add -A<br/>(変更 + 除外されていない新規ファイルを登録)"]
    B --> C[git write-tree<br/>ツリーオブジェクトを作成]
    C --> D[git commit-tree<br/>親 = HEAD でコミット作成]
    D --> E[一時ファイルを削除]
    E --> F[(wip コミット)]
 
    style A fill:#e8f1ff,stroke:#4a7bd0
    style F fill:#e6f7e6,stroke:#3a9a3a
```
 
### スクリプトの処理フロー
 
```mermaid
flowchart TD
    S([postStartCommand<br/>コンテナ起動時にバックグラウンド起動]) --> L[除外ファイルを探す]
    L --> B[300秒 sleep]
    B --> C[一時indexでスナップショットの<br/>ツリーを作成]
    C --> D{HEADのツリーと同じ?}
    D -- 同じ --> E[HEADをそのまま使う<br/>※未pushコミットを救う]
    D -- 違う --> G{前回のツリーと同じ?}
    G -- 同じ --> B
    G -- 違う --> F[HEADを親にwipコミットを作成]
    E --> H
    F --> H[wip/ブランチ名 へ force push]
    H --> I[ツリーIDを記録]
    I --> B
```
 
ポイント:
 
- **未追跡ファイルも含めて丸ごと保存**します(`.gitignore` と `autosave.ignore` の対象は除く)。
- 作業ツリー・本物のindex・stashリストは一切変更しません。`git add` 済みかどうかも作業中の状態として保たれます。
- 内容(ツリー)が前回と同じならpushをスキップします。コミットは毎回タイムスタンプが変わるため、SHAではなくツリーIDで比較しています。
- 変更がないときは `HEAD` をpushするので、コミット済みで未pushの内容もバックアップされます。
- バックアップ先は `wip/<現在のブランチ名>` で、本来のブランチとは分離されます。
- 除外ファイルはループのたびに読み直されるため、編集すれば**再起動なしで次回から反映**されます。
## セットアップ
 
### 1. ファイルを置く
 
```
.devcontainer/
├── autosave.sh        # 本体
├── autosave.ignore    # 除外ルール(gitignore形式)
└── devcontainer.json
```
 
`autosave.ignore` は同梱のサンプル(主要言語のモジュール・キャッシュ・ビルド成果物、秘密鍵、環境変数ファイルなどを収録)をそのまま使えます。
 
### 2. スクリプト
 
`.devcontainer/autosave.sh`
 
```bash
#!/usr/bin/env bash
# Automatically push the current work state (including untracked files)
# to `wip/<branch name>` at regular intervals.
#
# Env vars:
#   AUTOSAVE_INTERVAL      seconds between snapshots (default: 300)
#   AUTOSAVE_EXCLUDE_FILE  gitignore-format exclude file
#                          (default: <repo>/.devcontainer/autosave.ignore)
INTERVAL="${AUTOSAVE_INTERVAL:-300}"   # seconds
REPO_DIR="${1:-$(pwd)}"
LAST_TREE=""
 
cd "$REPO_DIR" || exit 1
REPO_DIR="$(pwd)"
 
EXCLUDE_FILE="${AUTOSAVE_EXCLUDE_FILE:-$REPO_DIR/.devcontainer/autosave.ignore}"
case "$EXCLUDE_FILE" in
  /*) ;;                                   # absolute path
  *)  EXCLUDE_FILE="$REPO_DIR/$EXCLUDE_FILE" ;;
esac
 
snapshot_tree() {
  # Build a tree of all files using a temporary index (the real index is untouched).
  # The exclude file is re-read on every run, so edits take effect without restart.
  local tmp tree opts=()
  [ -f "$EXCLUDE_FILE" ] && opts=(-c "core.excludesFile=$EXCLUDE_FILE")
 
  tmp=$(mktemp -u) || return 1
  cp "$(git rev-parse --git-path index)" "$tmp" 2>/dev/null
  tree=$(GIT_INDEX_FILE="$tmp" git "${opts[@]}" add -A >/dev/null 2>&1 \
         && GIT_INDEX_FILE="$tmp" git write-tree)
  rm -f "$tmp"
  [ -n "$tree" ] && echo "$tree"
}
 
[ -f "$EXCLUDE_FILE" ] || echo "[autosave] exclude file not found: $EXCLUDE_FILE (only .gitignore is applied)" >&2
 
while true; do
  sleep "$INTERVAL"
 
  branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null) || continue
  [ "$branch" = "HEAD" ] && continue                # detached HEAD is excluded
  head_sha=$(git rev-parse HEAD 2>/dev/null) || continue
 
  tree=$(snapshot_tree) || continue
  [ "$tree" = "$LAST_TREE" ] && continue            # skip if same as last time
 
  if [ "$tree" = "$(git rev-parse 'HEAD^{tree}')" ]; then
    sha="$head_sha"                                 # no changes: push HEAD as-is
  else
    sha=$(git -c user.name=autosave -c user.email=autosave@localhost \
          commit-tree "$tree" -p "$head_sha" -m "autosave: $(date -Is)") || continue
  fi
 
  if git push origin "$sha:refs/heads/wip/$branch" --force --quiet 2>/dev/null; then
    LAST_TREE="$tree"
  fi
done
```
 
実行権限を付けます。
 
```bash
chmod +x .devcontainer/autosave.sh
```
 
### 3. devcontainer.json に登録
 
`.devcontainer/devcontainer.json`
 
```json
{
  "postStartCommand": "nohup bash .devcontainer/autosave.sh \"$PWD\" >/tmp/autosave.log 2>&1 &"
}
```
 
`postStartCommand` はコンテナが**起動するたびに**実行されるので、停止→再開しても自動で復活します。
 
### 4. 反映
 
Codespaceを Rebuild するか、手動で一度起動します。
 
```bash
nohup bash .devcontainer/autosave.sh "$PWD" >/tmp/autosave.log 2>&1 &
```
 
## 設定
 
| 項目 | 方法 | デフォルト |
|---|---|---|
| 間隔 | 環境変数 `AUTOSAVE_INTERVAL`(秒) | 300 |
| 対象リポジトリ | 第1引数 | カレントディレクトリ |
| 除外ファイル | 環境変数 `AUTOSAVE_EXCLUDE_FILE`(絶対パス、またはリポジトリルートからの相対パス) | `.devcontainer/autosave.ignore` |
 
環境変数を変える例:
 
```json
{
  "containerEnv": {
    "AUTOSAVE_INTERVAL": "120",
    "AUTOSAVE_EXCLUDE_FILE": ".devcontainer/my-exclude.txt"
  }
}
```
 
## 除外ルール(autosave.ignore)
 
書式は `.gitignore` と同じです。コメント(`#`)、ディレクトリ指定(`dir/`)、ワイルドカード、否定(`!`)が使えます。
 
```gitignore
# 例
node_modules/
.env
.env.*
!.env.example     # 例外として .env.example はバックアップする
*.pem
```
 
### 除外しているものの例(同梱サンプル)
 
| カテゴリー | 対象 | 理由・リスク |
| --- | --- | --- |
| **Node.js系** | `node_modules/`, `.npm/`, `.yarn/cache/`, `.pnp.*`, `.next/`, `.nuxt/` | 容量が非常に大きく、コンテナ起動時に再生成できるため。 |
| **Python系** | `__pycache__/`, `.venv/`, `venv/`, `*.py[cod]`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/` | キャッシュや仮想環境。コンテナ環境で再構築可能。 |
| **Rust系** | `target/` | ビルド成果物でファイルサイズが巨大になりやすい。 |
| **Go系** | `vendor/` | モジュールをローカルにベンダーリングしていない限り不要。 |
| **Java / .NET / その他** | `.gradle/`, `build/`, `out/`, `obj/`, `dist/`, `_build/`, `.dart_tool/` | 自動生成ビルド成果物。 |
| **機密情報・環境変数** | `.env`, `.env.*`, `*.env`(`.env.example` 系は除く) | APIキーやパスワードの漏洩防止。 |
| **秘密鍵・証明書** | `*.pem`, `*.key`, `id_rsa`, `id_ed25519`, `*.p12`, `*.jks`, `.ssh/` | 認証情報の誤pushを防ぐ。 |
| **クラウド認証・IaC** | `.aws/`, `credentials.json`, `*.tfstate`, `*.tfvars` | state・変数には機密が入りやすい。 |
| **OS系一時ファイル** | `.DS_Store`, `Thumbs.db` | 不要なシステムメタデータ。 |
 
全リストは `autosave.ignore` を参照してください。
 
## 復元方法
 
Codespaceが削除された後でも、WIPブランチから復元できます。WIPコミットは作業状態の全ファイルを含む通常のコミットです。
 
```bash
git fetch origin
git checkout feature/xxx
 
# 作業ツリーにスナップショットの内容を丸ごと展開(未追跡だったファイルも復活)
git checkout origin/wip/feature/xxx -- .
```
 
差分だけ確認したい場合:
 
```bash
git diff feature/xxx origin/wip/feature/xxx
```
 
## 制限事項
 
- **除外ルールは未追跡ファイルにだけ効きます。** すでにgit管理下(追跡済み)のファイルは、パターンにマッチしてもバックアップされます。誤って `.env` などをコミットしている場合は `git rm --cached` で管理から外してください。
- **除外ルールに入っていない秘密情報はpushされます。** 独自の命名の認証ファイルがある場合は、`autosave.ignore` に追加してください。
- `build/`、`dist/`、`vendor/`、`*.jar` などは、プロジェクトによっては**ソースや必要なファイルを置いている**ことがあります。除外されて困る場合はサンプルから該当行を削除してください。
- 除外されたファイル(node_modules、.envなど)は復元できません。再インストール・再作成が必要です。
- `.gitignore` に `!pattern`(否定)がある場合、除外ルールより優先されて含まれることがあります。
- 巨大な未追跡ファイル(データセットなど)が除外ルールに入っていないとpushが重くなります。
- 最大でインターバル分(デフォルト5分)の作業は失われる可能性があります。
- pushにはリモートへの書き込み権限が必要です。権限がない場合は失敗してもスキップされます。
- WIPブランチはforce pushで上書きされ、履歴は残りません(常に「HEAD + 1コミット」)。不要になったら削除してください。

```bash
git push origin --delete wip/feature/xxx
```
 
## トラブルシューティング
 
| 症状 | 確認 |
|---|---|
| WIPブランチができない | `ps aux \| grep autosave` で起動確認、`git push origin HEAD:refs/heads/wip/test` が通るか確認、`/tmp/autosave.log` を確認 |
| 新規ファイルが入っていない | `git -c core.excludesFile=.devcontainer/autosave.ignore check-ignore -v <file>` で、どのルールにマッチしているか確認 |
| 除外したはずのファイルが入っている | 追跡済みでないか確認: `git ls-files <file>` |
| 除外ファイルが効いていない | `/tmp/autosave.log` に `exclude file not found` が出ていないか、パスを確認 |
| 動作が止まった | `bash .devcontainer/autosave.sh "$PWD" &` で再起動 |
 