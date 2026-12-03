# CLAUDE.md

英語の発音・リスニング練習アプリを、Ken と Nyankohihi さんの二人で作っているリポジトリ（公開リポジトリ）。**秘密（鍵・トークン・パスワード）や個人情報は、ファイル・コミット・PR に書かない。**

## 何があるか

| もの | 場所 |
|---|---|
| Kodama（話すとすぐ聞き返せる発音練習） | `index.html`, `app.js`, `style.css` |
| Speak Back（音声をプロジェクトにして、聞く → まねる） | `english-practice2.html`（Nyankohihi さんの担当。相談なしに書き換えない） |
| Mimic（Speak Back に3つの見た目を付けた試作） | `mimic/`（`mimic/tools/sync_from_speakback.py` で Speak Back から取り込む） |
| Mimic の iOS アプリ（Capacitor） | `app/`, `codemagic.yaml`（まだ未ビルド） |
| 決めたこと・計画・進み具合 | `docs/decisions.md`, `docs/roadmap.md`, `docs/PROGRESS.md` |

作業を始めるときは、まず `docs/PROGRESS.md` と `docs/decisions.md` を読む。

## コマンド

- ブラウザ版（Kodama・Speak Back）はビルド不要。ファイルをブラウザで開いて確かめる（マイクを使うので `localhost` か https で開く）。
- `cd app && npm run build` iOS アプリ用の `www` を作る（`npm run sync` は加えて `cap sync ios`）。依存の導入（`npm ci`）は先に Ken に確かめる。
- リスニング教材づくりの道具（`tools/content/`）はブランチ `claude/listening-content` にあり、既定ブランチにはまだ無い。テストは `cd tools/content && python3 -m unittest`。

## 決まり（共同作業に関わるもの）

- 返事・報告・PR の説明は日本語で書く（コード・コマンド・識別子はそのまま）。
- 作業は `claude/...` ブランチで行い、既定ブランチ `claude/serene-gauss-cpqufn` へのマージは Ken の OK を待つ。相方のファイル（特に `english-practice2.html`）は、相談してから変える。
- 公開リポジトリ。秘密（鍵・トークン・パスワード）や個人情報は、ファイル・コミット・PR に書かない。
- 進捗と変更点は、区切り・PR ごとに `docs/PROGRESS.md` に新しい順で追記する。決めたことは `docs/decisions.md` に残す。
- 終える前：触った所の確かめ → `/code-review` → `/security-review`（結果を PROGRESS に1行）。画面を変えたら、ブラウザで実際に開いて確かめる。
- 聞かずに進めてよい：読む・調べる・確かめ・`claude/...` ブランチでの変更・コミット・push・PR を作る。必ず聞く：既定ブランチへの取り込み、公開・課金・規約・データの形に触れる変更、ブランチ削除、リポジトリ設定、`npm ci`。
- 同じ作業を1日に2回以上するなら、スキル（`.claude/skills`）にする。

## Ken の Claude Code 向け（Ken 個人の決まり。Nyankohihi さんの作業には関係しない）

- 実装・調べ物は Opus／Sonnet のサブエージェントへ。Fable は課金・安全・公開の大きな計画の点検と、スキルを作ったあとの見直し1回だけ。
- 運用するコードは改修しやすく（大きく書き換えない・追加で止めない・取るデータは最初にまとめて決める）。
- Ken の作業はまずクラウドの Claude Code で。ローカルが要るときだけ PC の手順に。有料サブスクは契約しない。
- Ken への質問は、選択肢2〜3個とおすすめで（ボタンで答えられる形）。

### 学んだこと

- （まだなし。Claude が間違えたら同じ間違いをしないよう1行で追記する。上限20行）
