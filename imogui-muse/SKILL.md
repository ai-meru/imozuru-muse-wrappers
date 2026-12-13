# imoguiをMuseで使う（ラッパー）

## 位置づけ

- 手順の正本は上流 imogui の SKILL.md（`~/workspace/custom-skills/imogui/SKILL.md`、上流 MaryCache/imozuru 3.0.0・commit 21740091581f35d6d6e15dfa4c31b7fa84581c59 を無改造で配置したもの）。統合の進め方・検査・境界は、すべて上流の記述に従う。
- 本スキルは Muse との環境差分だけを持つ。上流と本スキルが食い違う点は、本スキルの読み替えを優先する。それ以外の点で上流ファイルを書き換えることはしない。
- imogui は imozuru の相棒スキルで、設置場所は imozuru と同階層（`~/workspace/custom-skills/imogui/` と `~/workspace/custom-skills/imozuru/` の兄弟配置）を維持する。単一トピックの主力経路が上流の相対参照（`../imozuru/references/gear3.md`、`../imozuru/scripts/`）で成り立っているため、この配置を崩さない。
- スクリプトは `~/workspace/custom-skills/imogui/scripts/imogui.py` を絶対パスで呼ぶ。

## 発動

- Muse にスラッシュコマンドは無い。「/imogui」と書かれた依頼も含め、上流 SKILL.md の description にある自然文の依頼（「集めた原文から洞察を出して」「点を線にして判断材料にまとめて」「前提が崩れる条件まで検証して」等）で発動する。
- 上流の「直接呼ばれたときは確認待ちを挟まず開始する」という趣旨は、自然文の依頼でもそのまま維持する。

## 保存先

- 既定の置き場は `~/workspace/research/`（上流の `~/research/` の読み替え、imozuru-muse ラッパーと共通）。shelf.json はこのフォルダ直下、横断洞察は `insights/<slug>/`、単一トピックの成果物は各話題フォルダ内に置く。
- imogui.py は引数駆動のため、呼び出し時に上記のパスを渡す（コード側の変更はしない）。
- 成果物（insight.html、view.html 等）を渡す段では、パスを示すだけでなく、ファイルを添付としてユーザーに届ける（Muse ではパスの提示だけではユーザーが開けないため）。

## Gear 3 経路と experiment.py

- 単一トピックの洞察は、imozuru 側の Gear 3 一式（gear3.md と ledger.py／article.py／experiment.py／audit.py／view.py／premises_watch.py）で進めるのが主力経路である。
- `experiment.py` はトピック内のコードを実行する設計である。この経路を使う場合は、その前提を事前にユーザーへ伝える（imozuru-muse ラッパーのギア制の節と同じルール）。
- imozuru が無い環境向けの単独フォールバック（imogui.py の synthesis 経路）は、当方の環境では通常使わない。

## 独立監査

- 上流 synthesis-method.md の独立監査は、外部のモデルやサービスへ資料を送らず、Muse のサブエージェント（`subagent.spawn` の別文脈）で満たし、`auditor_context` には `independent_subagent` を記録する。機密や個人データを含む資料を外部へ送信しない、という上流の境界を優先する。

## dashboard 連携

- 上流の dashboard.py が shelf.json と insight.html を読む連携は、Muse 側では dashboard --serve を使わない現行ルールのため実質未使用とする（imozuru-muse ラッパーの決定と同じ）。必要が出たらその時点で別途判断する。

## 更新

- 本スキルはユーザーの自作カスタムスキルで、上流の更新では上書きされない。上流の取り込み判断は GitHub上流リポジトリ更新通知（台帳）の運用に従い、取り込んだ場合は本スキルの読み替えが新しい上流 SKILL.md と食い違っていないか確認する。
- 上流本体（~/workspace/custom-skills/imogui/）は無改造が原則。差分が要る場合は本スキル側に書く。

## 検証済みの範囲

- 2026-12-11: 上流 3.0.0 の imogui を通読監査し、危険・不審な挙動なしを確認（レポートは ~/workspace/imogui-audit/audit-report-20261211.md）。同日に ~/workspace/custom-skills/imogui/ へ無改造コピーし、diff で一致を確認。
- 2026-12-11: 実行検証として、上流テスト tests/test_imogui.py の全133件が成功。設置済み imogui.py の実地確認では、catalog（~/workspace/research、トピック2件を検出）と init（雛形作成）が終了コード0、空の雛形への check が終了コード1（検証 FAIL）を返し、終了コード契約どおりの挙動を確認した。さらに想定データ（上流テストの正例）で check --strict が PASS（終了コード0）、build が終了コード0で insight.md／insight.html を生成するところまで確認した。Muse のスキル検索で imogui／imogui-muse が認識されることも確認済み。単一トピック Gear 3 経路も、実トピックのコピー上で ledger.py init→add-fact→verify、article.py check、view.py build --gear 2（PASS_WITH_DISCLOSURE で view.html 生成）まで実走確認した。
