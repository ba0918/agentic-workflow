# agentic-workflow

開発を進めるための skill（`skills/ba0918-*/`）を配る skill 集。
フレームワークではない。
`skills/ba0918-*/` を `~/.claude/skills/` に置くだけで動き、実行環境や状態ストアや script を持たない。

## 正本

| 文書 | 役目 |
|---|---|
| `docs/principles.md` | 利用者が自分の言葉で書いた理念。最上位 |
| `docs/spec/workflow.md` | 開発ワークフローの約束を人向けに書いた仕様書。ワークフローの skill 本文はこれを写した物 |
| `docs/spec/change-agreement.md` | 永続の仕様書と作業ブランチ限りの変更の合意の役割・寿命・承認と削除、細部の正本と突き合わせの境界の約束を人向けに書いた仕様書。専用の skill は持たず、brainstorm、plan、cycle、implement、review、using-workflow、iterate、investigate の本文に写す |
| `docs/spec/spec-documents.md` | 仕様書を責務ごとに分け、1 つの事実を 1 か所に置いてリンクで参照させる約束を人向けに書いた仕様書 |
| `docs/spec/investigate.md` | 調査 skill（investigate）の約束を人向けに書いた仕様書。review の description に足した起動語（検証、動作確認、実装確認）の根拠もこの文書 |
| `docs/spec/iterate.md` | 小さいタスク skill（iterate）の約束を人向けに書いた仕様書。仕様書も手順書も要らない小さいタスクを review 付きで回す入口で、cycle の本文を読み替えて使う |
| `docs/spec/merge.md` | cycle と iterate が収束した後に、人を待たずにマージまで進める設定の約束を人向けに書いた仕様書。設定はプロジェクトの指示に書いたリポジトリだけで効く |
| `docs/spec/screens.md` | 画面がある依頼で、作る前に人と合意する物と、出来た画面をそれと照合する約束を人向けに書いた仕様書。専用の skill は持たず、brainstorm、cycle、implement、review、iterate、using-workflow の本文に写す |
| `docs/spec/using-workflow.md` | 入口 skill（using-workflow）の約束を人向けに書いた仕様書。新しい依頼をどの skill から入れるかを決め、質問と雑談は skill へ送らずそのまま応える |
| `CONTEXT.md` | 用語集。二通りに読める言葉の定義と、使わない言い換え |
| `skills/ba0918-<name>/` | skill 本文（`SKILL.md`）と参照資料（`references/`）。LLM 向けの英語 |

食い違ったら、理念を最上位とする。
仕様書が拘束するのは、責務、外部契約と不変条件、恒久的な禁止、却下した案だけで、これらは skill 本文より優先する。
過去に書かれた仕様書の `作る物` の節は、現行の振る舞いを拘束しない。
それらと矛盾しない細部の振る舞いは、`skills/` が正本である。

## 縛り

- skill の責務を越える物は、実利用で必要だった実績が無ければ持たない
- 記録するのは git に痕跡が残らない情報だけ。進捗は git log から読む。編集ロックを作らない
- skill 本文と参照資料は減る方向が基本。行数の目安は各仕様書の冒頭にあり、目安を超えたら責務が過剰になっていないかを疑う合図である
- skill 本文から仕様書や他の文書をパスで参照しない（出力先と実行時の入力は例外）
- commit メッセージに工程名や指摘の ID を書かない

## 検査

- `bun install` のあと `bun run lint:docs`（`docs/` の Markdown に textlint）。pre-commit（lefthook）と Claude Code の Stop hook からも同じ物を呼ぶ
- `bunx skills-ref validate skills/ba0918-<name>` で skill の形式を検査する。検査器の版は `package.json` と `bun.lock` で固定している
- CI（`.github/workflows/ci.yml`）は push と pull request のたびに同じ検査を走らせ、加えて版の宣言 3 つの一致を検査する
- `.textlintrc.json` の `preferInBody` は「である」。`CONTEXT.md` は定義行に句点を付けない形式なので `.textlintignore` で外している

## 配布と版

- 配る物は `skills/` の中身だけ。配布経路（Claude Code、Codex CLI、OpenCode、APM、`gh skill` / `npx skills`）と入れ方は `README.md` にある
- 版の正本は `.claude-plugin/plugin.json` の `version`。`.claude-plugin/marketplace.json` の `plugins[0].version` と `package.json` の `version` はそれに従う写しで、CI が一致を検査する
- 利用者から見える変更（skill の指示が変わる、skill が増える、入れ方が変わる）は `CHANGELOG.md` の `Unreleased` に、その変更を入れる commit で書く。skill の指示の意味が変わる変更は **BREAKING** を付けて分ける
- 公開は `/release`（`.claude/commands/release.md`）で行う。版を決め、`Unreleased` を版の見出しに昇格し、検査を通し、人の承認の後に commit して `main` に push する。tag は手元で打たない
- release workflow（`.github/workflows/release.yml`）は `main` への push で動く。`CHANGELOG.md` に版の見出しがある commit だけを公開対象と判定する。CI の検査を通した後でその commit に tag を打ち、見出しの節をそのまま release note にした GitHub release を作る
- 公開した tag は動かさない。公開後の直しは次の版で出す

## 置き場

人が承認した文書は `docs/`、LLM が書いた記録は `.agents/`（git 管理外）。
変更の合意は、人が承認するが作業ブランチ上の `docs/changes/` にだけ置き、収束（「未確認あり」を含む）したとき cycle が消す。取り込み先のブランチに `docs/changes/` は入らない。
手順書は例外で、承認しないが作業ブランチ上の `docs/plans/` にコミットし、収束したとき cycle が消す。
作業ブランチの `docs/plans/` にある手順書が、そのブランチで進行中の作業を表す。取り込み先のブランチに手順書は入らない。
画面の合意、画面の見本、照合の検査、証拠も作業ブランチの上だけに置き、収束したとき cycle が消す。置き場は作業ブランチ上の `visual-check/` で、プロジェクトの指示に別の置き場が書かれていればそちらを使う。「未確認あり」で終えたときは、画面の合意の成功の条件が未確認なら残す。画面の合意は人が承認するが、`docs/` には置かない。

## 開発中の skill の読ませ方

このリポジトリで作業するときは、`.claude/skills/` にある symlink（`skills/ba0918-*` を向く）で開発中の skill を読む。
同じ名前の skill を `~/.claude/skills/` に置かない。Claude Code は個人スコープをプロジェクトスコープより優先するので、置くと開発版が読まれなくなる。
他のプロジェクトで使うときは、そのプロジェクトで `apm install ba0918/agentic-workflow` を打って配布版を入れる。
