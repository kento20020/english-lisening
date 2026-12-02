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
- 作業は `claude/...` ブランチで行い、既定ブランチへのマージは Ken の OK を待つ。相方のファイル（特に `english-practice2.html`）は、相談してから変える。
- 進捗と変更点は、区切り・PR ごとに `docs/PROGRESS.md` に新しい順で追記する。決めたことは `docs/decisions.md` に残す。
- PR の点検は `/code-review`。マージを頼む前に `/security-review` を走らせ、結果を PROGRESS に1行。
- 画面を変えたら、ブラウザで実際に開いて確かめる。
- 同じ作業を1日に2回以上するなら、スキル（`.claude/skills`）にする。
- Ken への質問は、ボタンや選択肢で答えられる形にする。

### 学んだこと

- （まだなし。Claude が間違えたら同じ間違いをしないよう1行で追記する。上限20行）
