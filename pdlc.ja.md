---
layout: default
title: PDLC
permalink: /pdlc/
lang: ja
wide: true
release:
  repo: kanfu-panda/pdlc-skills
  version: 1.7.61
description: PDLC — AI コーディングエージェントに「証拠」を出させるオープンソースの Claude Code プラグイン。39 個のコマンドで PRD → 設計 → TDD → 実装 → レビュー → リリースを進め、各ステップの合否は AI の「できました」ではなくテストコマンドの終了コードで決まる。遅い SQL・EXPLAIN・デッドロックの診断と品質レポートも。Codex・Copilot・Cursor にも導入可能。MIT ライセンス。
---

<div class="hero-section">
    <div class="hero-content">
        <h1>PDLC</h1>
        <p><strong>Claude Code</strong> に「製品開発ライフサイクル」ワークフローを追加するオープンソースプラグイン。</p>
        <p>39 個の標準化されたステージがすべてスラッシュコマンドとして公開。すべての成果物がディスクに保存され、すべてのステージが状態マシンを更新し、実装前に失敗するテストが必要——テストが通ったかどうかは AI の自己申告ではなく終了コードで判定。「ソフトな慣習」を「ハードな契約」へ。</p>
        <div class="hero-links">
            <a href="https://github.com/kanfu-panda/pdlc-skills" class="cta-button">GitHub で見る →</a>
            <a href="#install" class="github-link">インストール</a>
        </div>
    </div>
</div>

<div class="content-section" markdown="1">

<div class="about-section">
    <h2>✨ なぜ PDLC が必要か</h2>
    <div class="about-grid">
        <div class="about-card">
            <h3>📝 成果物がディスクに保存</h3>
            <p>各ステージが <code>docs/</code> 配下に実ファイルを生成。「PRD が会話の中だけに存在する」状態を排除。<code>git diff</code> で AI の実際の作業を確認できます。</p>
        </div>
        <div class="about-card">
            <h3>📊 機能ごとの状態マシン</h3>
            <p><code>docs/.pdlc-state/&lt;feature-id&gt;.json</code> がすべてのステージ遷移を記録。<code>/pdlc-status</code> で各機能の現状が即座に分かります。</p>
        </div>
        <div class="about-card">
            <h3>🚦 テストファースト</h3>
            <p>厳格な TDD レッドライトゲート。失敗するテストが存在しない限り実装は進めません。「あとでテスト追加する」を許しません。</p>
        </div>
        <div class="about-card">
            <h3>🔍 ハンドオフ前のセルフチェック</h3>
            <p>各ステージは次へ進む前に自己監査を実行。ズレはステージ境界で検出され、レビューまで持ち越されません。</p>
        </div>
        <div class="about-card">
            <h3>🛠️ 自動修復は 1 回のみ</h3>
            <p>自動修復ループは最大 1 回のみ実行。解決しない問題は人間にエスカレートし、「修正 → 確認 → 修正」の無限ループを防ぎます。</p>
        </div>
        <div class="about-card">
            <h3>🧭 明示的な next_step</h3>
            <p>各ステージが次のステップを宣言。マルチステージのフローはコマンド駆動で、暗黙の記憶に頼りません。</p>
        </div>
        <div class="about-card">
            <h3>🔁 自律収束（Loop エンジニアリング）</h3>
            <p><code>/pdlc-loop-run</code> が <code>tdd → implement → review</code> を、機能がレビューを通過してリリース待ちになるまで無人で駆動——毎ラウンド状態マシンを読んで次を決定、堅牢なガードレール（上限停止 / fail-stop / stuck-stop）付き。複数機能をまとめて進めるときは <code>bin/pdlc-loop.sh --parallel N</code> が機能ごとに独立した git worktree を用意し、依存順に並べます。リリースは常に人間のゲート。</p>
        </div>
        <div class="about-card">
            <h3>✅ 常設の品質ゲート</h3>
            <p><code>/pdlc-test-setup</code> は各テストコマンドを<strong>実際に実行して確認してから</strong>設定に書き込みます。通らないものは空欄にし補い方を明記——検証していないコマンドは決して書きません（誤ったコマンド 1 本が下流すべてのステージの判定を汚染するため）。<code>/pdlc-quality</code> はそれを基に品質レポートを生成し、依存ゼロでダブルクリックで開ける HTML（印刷・署名可）も出力します。</p>
        </div>
        <div class="about-card">
            <h3>🧾 合否は終了コードで決まる</h3>
            <p>各ステージの最後に、同梱の進行スクリプトが自らテスト・カバレッジ・lint を実行し、実際の終了コードを状態マシンに書き込みます。チェックが赤なら進みません。TDD で書いたテストを実装段階で書き換えた場合も進みません。テスト系のチェックが通らなければスクリプトが最大 2 回まで再実行し、結果が安定しないテストを名指しします。ただし再実行で緑になっても通過にはしません。AI の「全部通りました」は数えません。</p>
        </div>
        <div class="about-card">
            <h3>🎯 受け入れ基準ごとにテストを確認</h3>
            <p>PRD の受け入れ基準には 1 件ずつ番号が付き、テストにはどの基準を検証しているかを明記します。スクリプトが 1 件ずつ照合し、漏れがあれば名指しして先へ進めません。スキップされたテストは数えません。自動化できない基準は「人が確認」と印を付け、レビューとリリースの際に一覧で示します。</p>
        </div>
        <div class="about-card">
            <h3>🐢 パフォーマンスとデータベース</h3>
            <p>TDD が一覧・一括処理に SQL 発行回数のアサーションを書くので、N+1 はテストを赤にします。アプリ自身の SQL ログ（MyBatis・Hibernate・Django・GORM など）からも N+1 を探せます。スロークエリは総時間で Top N に整理し、スロークエリログがなければデータベース内蔵のステートメント統計を使います。EXPLAIN はフルスキャン、インデックスのない結合列、ファンアウト、列への関数適用、深い OFFSET を指摘。重複したインデックスや長期間使われていないインデックスも列挙。デッドロックログからは双方の SQL とロックを列挙し、マイグレーションは安全チェックリストと 1 件ずつ照合。MySQL・MariaDB・PostgreSQL 共通、読み取り専用で DB には接続しません。</p>
        </div>
        <div class="about-card">
            <h3>🌐 Claude Code 以外のツールでも</h3>
            <p>Claude Code で最も完全にサポート（プラグイン + ステータスバー + Loop エンジン）。同じ単一ソースの SKILL 本文は <strong>Codex</strong> にネイティブ skill として投影されるほか、<strong>Agent Skills オープン標準</strong>向けにも投影され、Copilot・Gemini CLI・OpenCode などから読み込めます——機能ごとの状態マシンはツール間で引き継がれます。</p>
        </div>
    </div>
</div>

<div class="recent-posts">
    <h2>🎯 こんなときに役立ちます</h2>
    <div class="post-grid">
        <div class="post-card">
            <div class="post-content">
                <h3>機能をエンドツーエンドで実装</h3>
                <p class="post-excerpt"><code>/pdlc-feature ログインに電話番号認証を追加</code> — PDLC が PRD → 設計 → TDD → 実装 → レビューまでをつなぎ、各ステージで成果物を保存し、最後に <code>/pdlc-ship</code> でのリリースを案内します。小さな機能なら <code>--lite</code> で PRD レビューと技術設計を省けます。要件が大きすぎるときは、先に何回かに分けることを提案します。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>監査可能なバグ修正</h3>
                <p class="post-excerpt"><code>/pdlc-fix 空リストでのページネーションクラッシュ</code> — 特定、再現、修正、テスト、ドキュメント化。<code>docs/04_testing/defects/</code> 配下の欠陥記録は会話より長く残ります。本番のスタックトレースを貼る、またはログのパスを渡すだけでも、根本原因の例外を見つけ、プロジェクト内で最初に見るべき行を特定します（Java / Kotlin・Python・Go・Rust・Node.js）。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>機能ごとの進捗を一目で把握</h3>
                <p class="post-excerpt"><code>/pdlc-status</code> がすべての状態マシンファイルを読み、PRD 段階・TDD レッドライト・リリース可能、といった状態を一画面で表示します。<code>--branches</code> を付けると、ほかのブランチにあるチームメンバーの進捗もまとめ、同じ機能が 2 つのブランチで別々に進んでいれば事前に知らせます。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>途中で要件が変わった</h3>
                <p class="post-excerpt"><code>/pdlc-prd &lt;feature-id&gt; --change "割引の条件を 200 に変更"</code> —— PRD を更新し、影響を受ける受け入れ基準・設計・テスト・コードを列挙します。どの段階からやり直すかはあなたが確認します。文書を直接書き換えた場合も見逃しません。テストとコードが追いついていなければ、以降のステージで止まります。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>作業を何人かで分担する</h3>
                <p class="post-excerpt"><code>/pdlc-task plan &lt;feature-id&gt;</code> —— 実装とテストの各タスクに、変更するファイル、対応する受け入れ基準、依存するタスクを明記します。依存関係のないタスクは同じファイルを変更しないので、手分けして進められます。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>レガシープロジェクトを取り込む</h3>
                <p class="post-excerpt"><code>/pdlc-adopt scan</code> でまずヘルスチェックレポート（文字列連結の SQL、ハードコードされたパスワードなど、ファイルと行番号付き）を出し、<code>init</code> でベースライン文書を逆生成して PDLC のディレクトリ構成を整えます —— コードには手を加えません。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>トレンド付きの振り返り</h3>
                <p class="post-excerpt"><code>/pdlc-retro</code> が今期と過去の状態マシンデータを比較 — 「レビュー通過率の低下」「今期は TDD レッドライトがスキップされた」などのトレンドが浮き彫りに。作業時間とステージ間の待ち時間は分けて集計し、結果が安定しないことの多いテストも一覧にします。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>古いコードも安心してリファクタリング</h3>
                <p class="post-excerpt"><code>/pdlc-refactor 注文サービスを分割</code> —— 着手前にテストとチェック設定を控えておき、最後にチェックを再実行して照合します。既存のテストが書き換えられていれば、あなたが承認しない限り進みません。単体テストが赤い、または存在しない場合は、先にテストを整えます。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>テストが全部通っても見逃さない</h3>
                <p class="post-excerpt"><code>/pdlc-review</code> は変更した API を本番バージョンと 1 項目ずつ比べ、既存の呼び出し側を壊す変更を指摘します。タイムアウト・リトライ・冪等性・トランザクション境界・文字列連結の SQL も確認し、お金・在庫・クーポンに関わる書き込みは冪等でなければ通しません。送信とアップロードの処理では、応答を待たないリトライ、送信中にダイアログを閉じた場合、画像や圧縮ファイルを展開したときのメモリ使用量も確認します。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>Java サービスの停止・CPU 高騰・メモリ不足</h3>
                <p class="post-excerpt"><code>/pdlc-fix 注文サービスがときどき固まる</code> —— まず書き出すべきファイルを案内し、スレッドダンプ・ヒープのオブジェクト統計・OutOfMemoryError のログから、デッドロック、枯渇した接続プール、CPU を最も使っている行、増え続けるオブジェクトを見つけて、プロジェクトのコードに対応付けます。Java 8 以降に対応、読み取り専用でサーバーには接続しません。証拠が足りなければ「判定できない」と伝えます。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>API や SQL が遅い</h3>
                <p class="post-excerpt"><code>/pdlc-perf 注文検索の P95 を 50ms 以下に</code> —— まずベースラインを測り、1 項目ずつ変えて同じコマンドで再計測。EXPLAIN の指摘には MySQL と PostgreSQL それぞれの直し方が付き、レポートには改善前後の実測値が残ります。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>ときどきタイムアウト、ログにデッドロック</h3>
                <p class="post-excerpt"><code>/pdlc-adopt scan --locks innodb-status.txt</code> —— デッドロック双方の SQL とロック、長時間トランザクション、ロック待ちを列挙し、原因が読み取れれば直し方も示します。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>リリース前の品質確認、そしてリリース</h3>
                <p class="post-excerpt"><code>/pdlc-quality</code> はカバレッジ・コアフロー E2E・lint・性能予算の合否表を出し、<code>/pdlc-ship</code> はレビュー済みの機能をまとめて CHANGELOG とリリースノートを書きます。タグを打つかどうかは人が判断します。チーム独自の手順でリリースした場合は、<code>--record &lt;バージョン&gt;</code> で機能をリリース済みとして記録するだけにできます。</p>
            </div>
        </div>
        <div class="post-card">
            <div class="post-content">
                <h3>どのコマンドを使えばいいかわからない</h3>
                <p class="post-excerpt"><code>/pdlc-help ときどき API がタイムアウトする</code> —— プロジェクトの現状を見てから、使うコマンドと順番を提案します。<code>/pdlc-adopt note</code> は <code>CLAUDE.md</code> / <code>AGENTS.md</code> に短い使い方メモを書き込み、新しいセッションや別のツールの AI にも、このプロジェクトが PDLC を使っていることを伝えます。</p>
            </div>
        </div>
    </div>
</div>

<div class="about-section">
    <h2>📦 39 個のコマンド、3 層構成</h2>
    <div class="about-grid">
        <div class="about-card">
            <h3>第 1 層 · エントリポイント（4）</h3>
            <p><code>/pdlc-feature</code> · <code>/pdlc-fix</code> · <code>/pdlc-status</code> · <code>/pdlc-help</code></p>
            <p style="opacity: 0.75; font-size: 0.9em;">一文のプロンプトがチェーン全体を駆動。</p>
        </div>
        <div class="about-card">
            <h3>第 2 層 · ステージ（11）</h3>
            <p><code>prd</code> · <code>design</code> · <code>tdd</code> · <code>implement</code> · <code>review</code> · <code>e2e</code> · <code>refactor</code> · <code>ship</code> · <code>deploy</code> · <code>retro</code> · <code>task</code></p>
            <p style="opacity: 0.75; font-size: 0.9em;">個別ステージを細かく制御。</p>
        </div>
        <div class="about-card">
            <h3>第 3 層 · ツール（24）</h3>
            <p>テスト基盤 / 品質ゲート / UI 設計 / DB 設計とマイグレーション / アーキ / セキュリティ / 性能（スロークエリ・EXPLAIN・ロック診断）/ コード生成 / サービス追加 / アプリ追加 / i18n / changelog / bootstrap / adopt（プロジェクト向け AI メモを含む）/ onboard / 自律収束ループ / 設定（ステータスバー・ガード）/ 機能リレーション / 標準管理 / 等</p>
            <p style="opacity: 0.75; font-size: 0.9em;">必要に応じて明示的に呼び出す専門ステージ。</p>
        </div>
        <div class="about-card">
            <h3>配布形式</h3>
            <p>標準的な <strong>Claude Code プラグイン</strong> として配布。インストール後は <code>~/.claude/plugins/pdlc/</code>。ほかのツールには <code>npx skills add kanfu-panda/pdlc-skills</code> で 37 個の skill を導入できます。</p>
            <p style="opacity: 0.75; font-size: 0.9em;">MIT ライセンス、GitHub 公開。</p>
        </div>
    </div>
</div>

<h2 id="install">⬇️ インストール</h2>

<div class="about-grid">
    <div class="about-card">
        <h3>ワンライナー（グローバル）</h3>
        <p><code>~/.claude/plugins/pdlc/</code> にインストール。clone 不要。</p>
        <pre><code>curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --global</code></pre>
    </div>
    <div class="about-card">
        <h3>プロジェクト単位</h3>
        <p>特定プロジェクトの <code>.claude/plugins/pdlc/</code> にインストール。</p>
        <pre><code>curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --project /path/to/my-project</code></pre>
    </div>
</div>

### Claude Code ネイティブコマンドの場合

Claude Code の plugin CLI を直接使う場合：

```bash
claude plugin marketplace add kanfu-panda/pdlc-skills
claude plugin install pdlc@pdlc-skills
```

### アップグレードと必要なもの

```bash
curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --upgrade --global
```

状態の進行、EXPLAIN チェック、ループ駆動のスクリプトには `jq` 1.6 以上が必要です。macOS は `brew install jq`、Linux は `apt install jq`、Windows は `winget install jqlang.jq`（Git for Windows も必要。Windows 対応はシミュレーションでの検証のみで、実機ではまだ確認していません）。各バージョンの変更点は [Releases](https://github.com/kanfu-panda/pdlc-skills/releases) を参照してください。

### インストール確認

```bash
claude plugin list | grep pdlc
# 期待値: pdlc@pdlc-skills  Version: {{ page.release.version }}  Status: ✔ enabled
```

Claude Code セッションを再起動後、入力欄で `/` を入力し `pdlc-` と打ち始めれば、autocomplete に 39 個のサブコマンドすべてが表示されます。

## 🧪 3 ステップで始める

```bash
# 1. インストール
curl -fsSL https://raw.githubusercontent.com/kanfu-panda/pdlc-skills/main/install.sh \
  | bash -s -- --global

# 2. 機能を実装（Claude Code 内）
/pdlc-feature ログインに画像認証を追加

# 3. バグを修正
/pdlc-fix 空リストでのページネーションクラッシュ
```

進捗確認はいつでも `/pdlc-status`。どのコマンドを使うか迷ったら `/pdlc-help <やりたいことを一文で>`。

## 🛡️ Iron Law（鉄則）

成果物を生成する第 1 層 / 第 2 層のすべてのステージは、6 つの不変条件を満たす必要があります。読み取り専用ステージ（`/pdlc-status` など）は例外。

1. **ディスクに保存** — すべての成果物は実ファイル、チャット出力だけではない
2. **状態マシンを更新** — 完了したステージは必ず `docs/.pdlc-state/<feature-id>.json` を書く
3. **テストファースト** — 失敗するテストが存在しない限り実装できない（TDD レッドライト）
4. **セルフチェック** — 各ステージはハンドオフ前に自己監査を実行
5. **自動修復は 1 回のみ** — 自動修正ループは最大 1 回まで、解決しない問題は人間に委ねる
6. **状態は必ず進める** — 成功したステージは `current_stage` を必ず進める。進まなかったステージは黙って戻らず明示的に失敗し、自律ループが古い状態で空回りしないようにする

## 📁 ターゲットプロジェクトの契約

ステージ実行時、プロジェクト内の以下のパスを読み書きします：

```
docs/00_standards/coding/                          # コーディング規約（読み取り専用）
docs/00_standards/test-commands.yml                # テスト / カバレッジ / lint コマンド（合否は終了コード）
docs/01_requirements/prd/                          # PRD
docs/02_design/{api,database,architecture,ui-ux}/  # 技術設計
docs/03_development/                               # 開発者マニュアル
docs/04_testing/{unit-tests,e2e-tests,defects,...} # テスト & 欠陥
docs/05_deployment/                                # デプロイドキュメント
docs/06_tasks/                                     # ステージ内タスク追跡
docs/07_reviews/{doc,code,design,retro,quality}/   # レビュー記録と品質レポート
docs/.pdlc-state/<feature-id>.json                 # 機能ごとの状態マシン
CLAUDE.md / AGENTS.md                              # プロジェクト向け PDLC 使い方メモ（/pdlc-adopt note、任意）
```

<h2 id="posts">📚 関連記事</h2>

PDLC の背景にある考え方を、概念から実プロジェクトでの通し実践まで。リリース記事もあわせてどうぞ：

{% include project-posts.html project="pdlc" %}

## 📄 ライセンス

MIT。使用、フォーク、リリース、すべて自由。ソースコード、Issue、完全なドキュメント：**[github.com/kanfu-panda/pdlc-skills](https://github.com/kanfu-panda/pdlc-skills)**。

## ❓ よくある質問

**Q: Claude Code 以外でも使えますか？**
PDLC は Claude Code で最も完全にサポートされます —— ステータスバーと自律収束ループを備えた完全なプラグイン。ほかのツールは [Agent Skills オープン標準](https://agentskills.io/specification) 経由で使えます：`npx skills add kanfu-panda/pdlc-skills` で Codex・Copilot・Cursor・Gemini CLI などを選んで導入するか、`install.sh --target agents | codex` で公式バリデーターを通過した投影版を導入します。エンドツーエンドで検証済みなのは Claude Code・Codex・GitHub Copilot CLI・Grok CLI で、後の 3 つは実機で状態整合性の受け入れゲート（わざと赤いテストを用意し、checks が実際の終了コードから来ているかを確かめる）を通過しています。Codex では `adapters/codex-loop-run.sh` で自律的な `tdd → implement → review` 収束ループも回せます（リリースは引き続き人のゲート）。機能ごとの状態マシン（`docs/.pdlc-state/`）はツールをまたいで引き継げます。スラッシュコマンドのないツールでは `pdlc-feature で進めて：<要件>` と自然言語で頼めば十分です。プラットフォーム中立の[方法論ドキュメント](https://github.com/kanfu-panda/pdlc-skills/blob/main/docs/pdlc-methodology.md)をプロジェクトのルールに入れておくこともできます。

**Q: どのデータベースと言語に対応していますか？**
特定のデータベースや ORM には縛られません。スロークエリ・EXPLAIN・インデックス・ロック診断のスクリプトは MySQL・MariaDB・PostgreSQL のネイティブ出力（PostgreSQL の CSV / JSON ログを含む）を読み、読み取り専用で DB には接続しません。SQL 発行回数のアサーションはプロジェクト側の手段で数えます——Hibernate Statistics、datasource-proxy、Django の `assertNumQueries`、SQLAlchemy のイベント、sqlx の tracing、ステートメントログのどれでも構いません。テスト・カバレッジ・lint のコマンドは `docs/00_standards/test-commands.yml` に書くので、Java・Python・Go・Rust・Node のどれもこの 1 ファイルで動きます。`/pdlc-test-setup` は各コマンドを実際に一度走らせてから書き込みます。

**Q: 確認なしにコードを変更しますか？**
成果物を生成するステージは確かにファイルを書き込みます（`docs/` 配下と実装時はコードベース）。各ステージはセルフチェックを実行し、次に進む前に明示的にハンドオフを通知します。Claude Code 自体の権限確認プロンプトも通常通り機能します。

**Q: テンプレートをカスタマイズするには？**
リポジトリを clone → `references/templates/*.md` または `skills/pdlc-*/SKILL.md` を編集 → clone ディレクトリで `bash install.sh --global` を実行してカスタマイズ版をインストール。詳細は [CONTRIBUTING.md](https://github.com/kanfu-panda/pdlc-skills/blob/main/CONTRIBUTING.md)。

**Q: バグ報告 / ディスカッション？**
使い方・設計の議論は [GitHub Discussions](https://github.com/kanfu-panda/pdlc-skills/discussions)、確認済みのバグは [Issues](https://github.com/kanfu-panda/pdlc-skills/issues) へ。プライベートなセキュリティ報告は、リポジトリの [SECURITY.md](https://github.com/kanfu-panda/pdlc-skills/blob/main/SECURITY.md) を参照。

</div>
