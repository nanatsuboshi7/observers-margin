# 観察者の余白（ステージ3・小説・オーディオブック制作）

『観察者の記録（ステージ1）』『観察者の世界（ステージ2）』に続く三部作の完結編、ステージ3『観察者の余白（仮）』の執筆・統合ビルド・オーディオブック制作ワークスペースです。

## 関連ドキュメント
- [AGENTS.md](./AGENTS.md)：世界観・文体・執筆運用規約
- [docs/stage3-concept.md](./docs/stage3-concept.md)：ステージ3 構成案・プロローグ／仮エピローグ・各話候補
- [docs/ステージ3構想メモ.md](./docs/ステージ3構想メモ.md)：三部作の位置づけ・*It from Bit*・現実への帰還の構想メモ
- [docs/claude.md](./docs/claude.md)：*It from Bit* の物理的・哲学的背景整理
- [docs/chatgpt.md](./docs/chatgpt.md)：初期構想に対する構造フィードバック

## 基本ワークフロー

### 1. 統合原稿のビルド
```bash
python3 novel-studio/scripts/build.py
```
`src/` 配下の原稿を `src/book_order.json` の順序で結合し、`latest/novel.md` を生成します。

### 2. オーディオブック制作環境のセットアップ（初回のみ）
- 初回クローン時はサブモジュールを取得してください：
  ```bash
  git submodule update --init --recursive
  ```
- Python 仮想環境は共通の `../novel-studio/.venv` をシンボリックリンク（`ln -s ../novel-studio/.venv .venv`）で共用するか、本リポジトリ直下に `.venv` を作成してください。
- Azure TTS を利用する場合は、ルートに `.env`（`AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`）を配置します（未設定時は `novel-studio/.env` を参照し、それも未設定なら Edge-TTS へフォールバック）。

### 3. オーディオブック生成・スタジオ起動
```bash
# 一括差分生成＆配布データ出力（dist/audiobook/）
./.venv/bin/python novel-studio/scripts/build_audiobook.py

# ローカルWebスタジオ起動（微調整・辞書校正）
./.venv/bin/python novel-studio/run_studio.py
```
- 制作スタジオ：`http://localhost:8000`
- 読者ビュー：`http://localhost:8000/reader/`

ツールの詳細は [novel-studio/README.md](./novel-studio/README.md) を参照してください。
