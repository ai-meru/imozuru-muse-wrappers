# インストール手順

**日本語** | [English](INSTALL.md)

imozuru-muse-wrappers（imozuru／imogui の Muse 向けラッパー）の設置手順です。
上流スキル本体はこのリポジトリに含まれないため、上流リポジトリから基準 commit で取得して併せて配置します。

## 前提

- Muse のカスタムスキル置き場（標準では `~/workspace/custom-skills/`）が使えること
- 上流のスクリプトの実行に Python 3.10 以上が必要（上流の要件）
- 取得・配置には git が使えること

## 対応する上流

- リポジトリ：https://github.com/MaryCache/imozuru
- 版：3.0.0（タグ v3.0.0）
- 基準 commit：`21740091581f35d6d6e15dfa4c31b7fa84581c59`

この commit 以外の版では、ラッパーの読み替えが上流の記述と食い違う可能性があります。まず基準 commit で設置してください。

## 手順

1. 上流を取得する。

   ```bash
   git clone https://github.com/MaryCache/imozuru /tmp/imozuru-upstream
   cd /tmp/imozuru-upstream
   git checkout 21740091581f35d6d6e15dfa4c31b7fa84581c59
   ```

2. 上流スキルを無改造で配置する。配置先を `$SKILLS`（標準では `~/workspace/custom-skills`）とする。

   ```bash
   cp -R /tmp/imozuru-upstream/skills/imozuru "$SKILLS/imozuru"
   cp -R /tmp/imozuru-upstream/skills/imogui  "$SKILLS/imogui"
   ```

3. このリポジトリのラッパーを、その隣へ配置する。

   ```bash
   cp -R imozuru-muse "$SKILLS/imozuru-muse"
   cp -R imogui-muse  "$SKILLS/imogui-muse"
   ```

   最終形は次の4つが同階層に並ぶ配置です（imogui が `../imozuru/` を相対参照するため、この兄弟配置が必須です）。

   ```text
   $SKILLS/
     imozuru/        （上流・無改造）
     imogui/         （上流・無改造）
     imozuru-muse/   （このリポジトリ）
     imogui-muse/    （このリポジトリ）
   ```

4. ラッパーファイルの完全性を確認する（任意）。

   ```bash
   sha256sum -c SHA256SUMS.txt
   ```

   ※ SHA256SUMS.txt はこのリポジトリ内のラッパーファイルに対するものです。手順3の前に、このリポジトリのフォルダで実行してください。

5. Muse のスキル検索で `imozuru-muse` と `imogui-muse` が引けることを確認する。

## 運用上の注意（Muse 固有）

- Muse の VM ではホスト名が 198.18.0.0/15（予約帯域）に解決されるため、上流の `fetch.py`／`watch.py` の呼び出し単位で `IMOZURU_ALLOW_FAKE_IP=1` を付けます（ラッパーに明記済み。他のマシンでは付けません）。
- `chain.py` は OpenAlex のキーなし共有枠を使う前提で、429 が返る場合は代替手順に切り替えます（ラッパーに明記済み）。
- `dashboard.py --serve` は使わない前提でラッパーを書いています。
- Gear 3 の `experiment.py` はトピック内のコードを実行する設計です。使う場合はその前提を利用者へ伝えてください（ラッパーに明記済み）。
