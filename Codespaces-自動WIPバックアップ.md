<html><head></head><body><h1>Codespaces 自動WIPバックアップ</h1>
<p>Codespacesには「停止前にフックして止める」仕組みがないため、<strong>作業中の状態(未追跡ファイルも含む)を一定間隔で自動的にWIPブランチへpush</strong>しておき、未pushのまま失う事故を防ぎます。</p>
<p>重いライブラリ置き場・ビルド成果物・機密情報は、<strong>gitignore形式の除外ファイル(<code>autosave.ignore</code>)で自由に除外</strong>できます。</p>
<h2>仕組み</h2>
<h3>全体像</h3>
<pre><code class="language-mermaid">flowchart LR
    subgraph CS[Codespaces コンテナ]
        WT[作業ツリー&lt;br/&gt;変更 + 新規ファイル]
        LC[ローカルコミット&lt;br/&gt;未push]
        AS[autosave.sh&lt;br/&gt;5分ごとに実行]
        TI[(一時インデックス&lt;br/&gt;実物とは別ファイル)]
        EX[/autosave.ignore&lt;br/&gt;除外ルール/]
    end
    subgraph GH[GitHub リモート]
        MAIN[作業ブランチ&lt;br/&gt;feature/xxx]
        WIP[wip/feature/xxx&lt;br/&gt;自動バックアップ専用]
    end

    WT --&gt; AS
    LC --&gt; AS
    EX -- "core.excludesFile として読込" --&gt; AS
    AS &lt;--&gt; TI
    AS -- "git push --force&lt;br/&gt;(作業ツリー・本物のindexは変更しない)" --&gt; WIP
    MAIN -. "通常のpushとは別枠" .- WIP
</code></pre>
<h3>除外ルールの適用順</h3>
<p><code>git add -A</code> は次のルールを合算して「無視するファイル」を決めます。</p>
<pre><code class="language-mermaid">flowchart LR
    A[.gitignore&lt;br/&gt;リポジトリ共通] --&gt; D{未追跡ファイルが&lt;br/&gt;どれかにマッチ?}
    B[.git/info/exclude&lt;br/&gt;ローカル専用] --&gt; D
    C[autosave.ignore&lt;br/&gt;バックアップ専用] --&gt; D
    D -- マッチ --&gt; X[スナップショットに含めない]
    D -- マッチしない --&gt; Y[スナップショットに含める]
</code></pre>
<h3>スナップショットの作り方</h3>
<p>本物のindex(ステージ状態)には触れず、<strong>一時的なindexファイル</strong>を使ってスナップショットを作ります。</p>
<pre><code class="language-mermaid">flowchart TD
    A[本物のindexを一時ファイルにコピー] --&gt; B["GIT_INDEX_FILE=一時ファイル&lt;br/&gt;git -c core.excludesFile=autosave.ignore add -A&lt;br/&gt;(変更 + 除外されていない新規ファイルを登録)"]
    B --&gt; C[git write-tree&lt;br/&gt;ツリーオブジェクトを作成]
    C --&gt; D[git commit-tree&lt;br/&gt;親 = HEAD でコミット作成]
    D --&gt; E[一時ファイルを削除]
    E --&gt; F[(wip コミット)]

    style A fill:#e8f1ff,stroke:#4a7bd0
    style F fill:#e6f7e6,stroke:#3a9a3a
</code></pre>
<h3>スクリプトの処理フロー</h3>
<pre><code class="language-mermaid">flowchart TD
    S([postStartCommand&lt;br/&gt;コンテナ起動時にバックグラウンド起動]) --&gt; L[除外ファイルを探す]
    L --&gt; B[300秒 sleep]
    B --&gt; C[一時indexでスナップショットの&lt;br/&gt;ツリーを作成]
    C --&gt; D{HEADのツリーと同じ?}
    D -- 同じ --&gt; E[HEADをそのまま使う&lt;br/&gt;※未pushコミットを救う]
    D -- 違う --&gt; G{前回のツリーと同じ?}
    G -- 同じ --&gt; B
    G -- 違う --&gt; F[HEADを親にwipコミットを作成]
    E --&gt; H
    F --&gt; H[wip/ブランチ名 へ force push]
    H --&gt; I[ツリーIDを記録]
    I --&gt; B
</code></pre>
<p>ポイント:</p>
<ul>
<li><strong>未追跡ファイルも含めて丸ごと保存</strong>します(<code>.gitignore</code> と <code>autosave.ignore</code> の対象は除く)。</li>
<li>作業ツリー・本物のindex・stashリストは一切変更しません。<code>git add</code> 済みかどうかも作業中の状態として保たれます。</li>
<li>内容(ツリー)が前回と同じならpushをスキップします。コミットは毎回タイムスタンプが変わるため、SHAではなくツリーIDで比較しています。</li>
<li>変更がないときは <code>HEAD</code> をpushするので、コミット済みで未pushの内容もバックアップされます。</li>
<li>バックアップ先は <code>wip/&lt;現在のブランチ名&gt;</code> で、本来のブランチとは分離されます。</li>
<li>除外ファイルはループのたびに読み直されるため、編集すれば<strong>再起動なしで次回から反映</strong>されます。</li>
</ul>
<h2>セットアップ</h2>
<h3>1. ファイルを置く</h3>
<pre><code>.devcontainer/
├── autosave.sh        # 本体
├── autosave.ignore    # 除外ルール(gitignore形式)
└── devcontainer.json
</code></pre>
<p><code>autosave.ignore</code> は同梱のサンプル(主要言語のモジュール・キャッシュ・ビルド成果物、秘密鍵、環境変数ファイルなどを収録)をそのまま使えます。</p>
<h3>2. スクリプト</h3>
<p><code>.devcontainer/autosave.sh</code></p>
<pre><code class="language-bash">#!/usr/bin/env bash
# Automatically push the current work state (including untracked files)
# to `wip/&lt;branch name&gt;` at regular intervals.
#
# Env vars:
#   AUTOSAVE_INTERVAL      seconds between snapshots (default: 300)
#   AUTOSAVE_EXCLUDE_FILE  gitignore-format exclude file
#                          (default: &lt;repo&gt;/.devcontainer/autosave.ignore)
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
  [ -f "$EXCLUDE_FILE" ] &amp;&amp; opts=(-c "core.excludesFile=$EXCLUDE_FILE")

  tmp=$(mktemp -u) || return 1
  cp "$(git rev-parse --git-path index)" "$tmp" 2&gt;/dev/null
  tree=$(GIT_INDEX_FILE="$tmp" git "${opts[@]}" add -A &gt;/dev/null 2&gt;&amp;1 \
         &amp;&amp; GIT_INDEX_FILE="$tmp" git write-tree)
  rm -f "$tmp"
  [ -n "$tree" ] &amp;&amp; echo "$tree"
}

[ -f "$EXCLUDE_FILE" ] || echo "[autosave] exclude file not found: $EXCLUDE_FILE (only .gitignore is applied)" &gt;&amp;2

while true; do
  sleep "$INTERVAL"

  branch=$(git rev-parse --abbrev-ref HEAD 2&gt;/dev/null) || continue
  [ "$branch" = "HEAD" ] &amp;&amp; continue                # detached HEAD is excluded
  head_sha=$(git rev-parse HEAD 2&gt;/dev/null) || continue

  tree=$(snapshot_tree) || continue
  [ "$tree" = "$LAST_TREE" ] &amp;&amp; continue            # skip if same as last time

  if [ "$tree" = "$(git rev-parse 'HEAD^{tree}')" ]; then
    sha="$head_sha"                                 # no changes: push HEAD as-is
  else
    sha=$(git -c user.name=autosave -c user.email=autosave@localhost \
          commit-tree "$tree" -p "$head_sha" -m "autosave: $(date -Is)") || continue
  fi

  if git push origin "$sha:refs/heads/wip/$branch" --force --quiet 2&gt;/dev/null; then
    LAST_TREE="$tree"
  fi
done
</code></pre>
<p>実行権限を付けます。</p>
<pre><code class="language-bash">chmod +x .devcontainer/autosave.sh
</code></pre>
<h3>3. devcontainer.json に登録</h3>
<p><code>.devcontainer/devcontainer.json</code></p>
<pre><code class="language-json">{
  "postStartCommand": "nohup bash .devcontainer/autosave.sh \"$PWD\" &gt;/tmp/autosave.log 2&gt;&amp;1 &amp;"
}
</code></pre>
<p><code>postStartCommand</code> はコンテナが<strong>起動するたびに</strong>実行されるので、停止→再開しても自動で復活します。</p>
<h3>4. 反映</h3>
<p>Codespaceを Rebuild するか、手動で一度起動します。</p>
<pre><code class="language-bash">nohup bash .devcontainer/autosave.sh "$PWD" &gt;/tmp/autosave.log 2&gt;&amp;1 &amp;
</code></pre>
<h2>設定</h2>

項目 | 方法 | デフォルト
-- | -- | --
間隔 | 環境変数 AUTOSAVE_INTERVAL(秒) | 300
対象リポジトリ | 第1引数 | カレントディレクトリ
除外ファイル | 環境変数 AUTOSAVE_EXCLUDE_FILE(絶対パス、またはリポジトリルートからの相対パス) | .devcontainer/autosave.ignore

</body></html>