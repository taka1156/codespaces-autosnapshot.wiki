Codespacesには「停止前にフックして止める」仕組みがないため、**作業中の状態(未追跡ファイルも含む)を一定間隔で自動的にWIPブランチへpush**しておき、未pushのまま失う事故を防ぎます。

## 仕組み

### 全体像

```mermaid
flowchart LR
    subgraph CS[Codespaces コンテナ]
        WT[作業ツリー<br/>変更 + 新規ファイル]
        LC[ローカルコミット<br/>未push]
        AS[autosave.sh<br/>5分ごとに実行]
        TI[(一時インデックス<br/>実物とは別ファイル)]
    end
    subgraph GH[GitHub リモート]
        MAIN[作業ブランチ<br/>feature/xxx]
        WIP[wip/feature/xxx<br/>自動バックアップ専用]
    end

    WT --> AS
    LC --> AS
    AS <--> TI
    AS -- "git push --force<br/>(作業ツリー・本物のindexは変更しない)" --> WIP
    MAIN -. "通常のpushとは別枠" .- WIP
```

### スナップショットの作り方

本物のindex(ステージ状態)には触れず、**一時的なindexファイル**を使ってスナップショットを作ります。

```mermaid
flowchart TD
    A[本物のindexを一時ファイルにコピー] --> B["GIT_INDEX_FILE=一時ファイル<br/>git add -A<br/>(変更 + 新規ファイルを全部登録)"]
    B --> C[git write-tree<br/>ツリーオブジェクトを作成]
    C --> D[git commit-tree<br/>親 = HEAD でコミット作成]
    D --> E[一時ファイルを削除]
    E --> F[(wip コミット)]

    style A fill:#e8f1ff,stroke:#4a7bd0
    style F fill:#e6f7e6,stroke:#3a9a3a
```

`.gitignore` に書かれたファイルは `git add -A` の時点で除外されるので、`node_modules` などは含まれません。

### スクリプトの処理フロー

```mermaid
flowchart TD
    S([postStartCommand<br/>コンテナ起動時にバックグラウンド起動]) --> B[300秒 sleep]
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

- **未追跡ファイルも含めて丸ごと保存**します(`.gitignore` 対象は除く)。
- 作業ツリー・本物のindex・stashリストは一切変更しません。`git add` 済みかどうかも作業中の状態として保たれます。
- 内容(ツリー)が前回と同じならpushをスキップします。コミットは毎回タイムスタンプが変わるため、SHAではなくツリーIDで比較しています。
- 変更がないときは `HEAD` をpushするので、コミット済みで未pushの内容もバックアップされます。
- バックアップ先は `wip/<現在のブランチ名>` で、本来のブランチとは分離されます。

## セットアップ

### 1. スクリプトを置く

`.devcontainer/autosave.sh`

```bash
#!/usr/bin/env bash
# Automatically push the current work status (including untracked files) to `wip/<branch name>` on a regular basis
INTERVAL="${AUTOSAVE_INTERVAL:-300}"   # secconds
REPO_DIR="${1:-$(pwd)}"
LAST_TREE=""

cd "$REPO_DIR" || exit 1

snapshot_tree() {
  # Organize all files into a tree structure using a temporary index without modifying the actual index
  local tmp tree
  tmp=$(mktemp) || return 1
  cp "$(git rev-parse --git-path index)" "$tmp" 2>/dev/null
  tree=$(GIT_INDEX_FILE="$tmp" git add -A >/dev/null 2>&1 \
         && GIT_INDEX_FILE="$tmp" git write-tree)
  rm -f "$tmp"
  [ -n "$tree" ] && echo "$tree"
}

while true; do
  sleep "$INTERVAL"

  branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null) || continue
  [ "$branch" = "HEAD" ] && continue                # “detached HEAD” is excluded
  head_sha=$(git rev-parse HEAD 2>/dev/null) || continue

  tree=$(snapshot_tree) || continue
  [ "$tree" = "$LAST_TREE" ] && continue             # Skip if the content is the same as last time

  if [ "$tree" = "$(git rev-parse 'HEAD^{tree}')" ]; then
    sha="$head_sha"                                 # No changes: Push HEAD as-is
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

### 2. devcontainer.json に登録

`.devcontainer/devcontainer.json`

```json
{
  "postStartCommand": "nohup bash .devcontainer/autosave.sh \"$PWD\" >/tmp/autosave.log 2>&1 &"
}
```

`postStartCommand` はコンテナが**起動するたびに**実行されるので、停止→再開しても自動で復活します。

### 3. 反映

Codespaceを Rebuild するか、手動で一度起動します。

```bash
nohup bash .devcontainer/autosave.sh "$PWD" >/tmp/autosave.log 2>&1 &
```

## 設定

| 項目 | 方法 | デフォルト |
|---|---|---|
| 間隔 | 環境変数 `AUTOSAVE_INTERVAL`(秒) | 300 |
| 対象リポジトリ | 第1引数 | カレントディレクトリ |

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

- **`.gitignore` 対象のファイル(`node_modules`、`.env` など)は含まれません。** 意図的です。
- **`.gitignore` に入っていない秘密情報(鍵、トークン入りの設定ファイルなど)はpushされます。** 未追跡ファイルを丸ごと対象にしているため、秘密情報は必ず `.gitignore` に入れてください。
- 巨大な未追跡ファイル(ビルド成果物、データセットなど)も `.gitignore` に入っていなければ対象です。pushが重くなるので除外しておいてください。
- 最大でインターバル分(デフォルト5分)の作業は失われる可能性があります。
- pushにはリモートへの書き込み権限が必要です。権限がない場合は失敗してもスキップされます。
- WIPブランチはforce pushで上書きされ、履歴は残りません(常に「HEAD + 1コミット」)。不要になったら削除してください。

```bash
git push origin --delete wip/feature/xxx
```

## トラブルシューティング

| 症状 | 確認 |
|---|---|
| WIPブランチができない | `ps aux \| grep autosave` で起動確認、`git push origin HEAD:refs/heads/wip/test` が通るか確認 |
| 新規ファイルが入っていない | `.gitignore` に該当していないか `git check-ignore -v <file>` で確認 |
| 動作が止まった | `bash .devcontainer/autosave.sh "$PWD" &` で再起動 |


## バックアップ対象から除外すべき「重いライブラリ置き場・ビルド成果物」と「機密情報・環境変数」

| カテゴリー | 対象ディレクトリ / パターン | 理由・リスク |
| --- | --- | --- |
| **Node.js系** | `node_modules/`, `.npm/`, `.yarn/cache/`, `.pnp.*` | 容量が非常に大きく、コンテナ起動時に再生成できるため。 |
| **Python系** | `__pycache__/`, `.venv/`, `venv/`, `env/`, `*.py[cod]`, `.pytest_cache/`, `.mypy_cache/` | バイナリや仮想環境などの不要なキャッシュ。コンテナ環境で再構築可能。 |
| **Rust系** | `target/` | ビルド成果物でファイルサイズが巨大になりやすいため。 |
| **Go系** | `vendor/` | モジュールをローカルにベンダーリングしていない限り不要なため。 |
| **Java / その他** | `.gradle/`, `build/`, `dist/`, `out/`, `.next/`, `.nuxt/` | フレームワーク等の自動生成ビルド成果物。 |
| **機密情報・環境変数** | `*.env`, `.env.*` (※ `.env.example` は除く) | APIキーやパスワードなどの情報漏洩（セキュリティリスク）を防ぐため。 |
| **秘密鍵・証明書** | `*.pem`, `*.key`, `*.crt`, `id_rsa`, `id_ed25519`, `*.p12`, `*.jks` | リモートリポジトリへ誤って認証情報をプッシュしてしまうのを防ぐため。 |
| **OS系一時ファイル** | `.DS_Store`, `Thumbs.db` | 不要なシステムメタデータ。 |