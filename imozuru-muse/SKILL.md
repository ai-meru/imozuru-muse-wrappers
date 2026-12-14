# imozuruをMuseで使う（ラッパー）

## 位置づけ

- 手順の正本は上流 imozuru の SKILL.md（`~/workspace/custom-skills/imozuru/SKILL.md`、上流 MaryCache/imozuru 3.1.0・commit e9088064ea1ad4bd714d65791c9619a1a856e14b を無改造で配置したもの）。調査の進め方・止めどき・map.md の書式・境界は、すべて上流の記述に従う。
- 本スキルは Muse との環境差分だけを持つ。上流と本スキルが食い違う点は、本スキルの読み替えを優先する。それ以外の点で上流ファイルを書き換えることはしない。
- 調査を始める前に、上流 SKILL.md を通読する。references/ は上流の置き場（`~/workspace/custom-skills/imozuru/references/`）から、ギアに応じて段階的に読む。開始時は gear1.md と search-routes.md（海外言語は multilingual.md も）を読み、昇格したときだけ gear2.md／gear3.md を読む。tools.md、output-formats.md、watch.md は各所で参照を指示されたときに読む。
- スクリプトは `~/workspace/custom-skills/imozuru/scripts/` のものを絶対パスで呼ぶ。

## ギア制（3.0.0〜）

- 調べ方は上流の3段階ギア制（Gear 1〜3）に従う。既定は Gear 1 から始め、昇格条件を満たしたときだけ上のギアへ進む。
- 昇格の判定は上流 `scripts/frontier.py` で行う。Gear 1 の間は frontier.json を作らず、昇格を判定する時点で frontier.py の init／issue／escalate を呼ぶ。
- Gear 3 の `scripts/experiment.py` はトピック内のコードを実行する設計である。Gear 3 を使う場合は、その前提を事前にユーザーへ伝える。通常の利用は Gear 1 中心で、Gear 3 を通常は踏まない。

## 発動

- Muse にスラッシュコマンドは無い。「/imozuru」「$imozuru」と書かれた依頼も含め、上流 SKILL.md の description にある自然文の依頼（「芋づる式に調べて」「この分野をキャッチアップしたい」「原典ほしい」等）で発動する。
- 上流の「/imozuru watch <話題>」は、「imozuru で見張って <話題>」「〇〇の新着見て」の自然文に読み替える。

## 保存先

- 既定の置き場は `~/workspace/research/<話題>/`（上流の `~/research/` の読み替え）。中身の構成は上流の4層モデルに従う。層1（不変の原文：sources/、fetch-log.jsonl、corpus.jsonl）、層2（可変の探索・台帳：map.md、log.md、frontier.json、jobs/、ledger/）、層3（原稿：article.md）、層4（出力・監視：extracts.json、digest.json、report.html、digest.html、queries.jsonl、view.html、watch.tsv、watch/、watch-premises.jsonl）。
- 「4. 渡す」の段では、report.html / digest.html のパスを示すだけでなく、ファイルを添付としてユーザーに届ける（Muse ではパスの提示だけではユーザーが開けないため）。

## 検索と検索役

- 検索手段の読み替え: 通常の検索は `browser.search`、深い検索は `browser.deep_research`。上流の「まず普通の検索、欲しい種類が0件のときだけ深い検索」の切り替えはそのまま守る（深い検索は最初から使わない）。
- 検索記録（digest.py add へ渡す JSON）の "method" には、実際に使った手段を書く（`browser.search` / `browser.deep_research` / `xsh search` 等）。上流の既定値 "WebSearch" のままにしない。
- 検索記録には上流 gear1.md／search-routes.md のとおり `route`（探索ルートの ID、R1〜R6）と `deadends`（探したが無かった場所・検索語・理由）も付ける。前の周の queries.jsonl にある deadends は親が読み取り、次の周の検索役への依頼に転記する。route／deadends の形が誤っていると digest.py add は記録を保存せず終了コード1で止まるため、形は上流の雛形どおりにする。
- 検索役のヒット JSON に壊れた URL（例：`https://@github.com/...` の形式）が混ざることがある（2026-12-11 実測）。上流の規則どおり検索記録にはそのまま残し、map.md では正しい URL を使う。
- X の中を探す場合は、既存の xsh（Mac mini、SSH 経由）も検索役の道具に足してよい。
- 検索役の起動は `subagent.spawn`（上流の「自分の環境が持つサブエージェント起動ツール」の読み替え）。同時起動は2本まで、という上流の境界はそのまま。
  - Muse のサブエージェントはモデル選択ができない。そのことだけで「サブエージェントを使えない環境」とみなさず、上流の条件文どおり親と同じ設定の型で起動する。
  - 依頼文には上流の指定（用語・人・媒体・定番の資料の4点、「見つけた／探したが無い／探していない」の3区分、要約しない、末尾に検索ヒット JSON 全件）を入れる。加えて、検索記録 JSON の書き出し先として親が指定したファイルパス（例：`<話題フォルダ>/search-records/<検索役名>-round<N>.json`）を渡し、検索役自身にそのファイルへ JSON を直接書かせる。それ以外のファイルは書かないことも明示する。
  - 親は検索記録 JSON を手で書き写さない（2026-12-11 の実走評価で転記ミスが発生したため）。親は検索役が書いたファイルをそのまま `digest.py add` の標準入力に渡し、出力の件数（記録の本数・ヒット件数）を検索役の報告の件数と照合する。件数が合わなければ、書き写しで直さず検索役に書き直させる。
  - 既知一覧の受け渡し（飽和判定の材料）: 検索役に渡すときは、map.md の原文の表と用語節をファイルパスで示し、検索役自身に読ませる。親の文脈の引き継ぎに頼って一覧を渡したことにしない（引き継ぎ任せにすると欠け・肥大化のどちらも起き、飽和の分子・分母がぶれるため）。

## Web取得

- 第一選択は上流の `fetch.py`（取得と本物検査）。使い方・ファイル名の付け方は上流 SKILL.md と references/tools.md のとおり。
- 候補が GitHub リポジトリのときは、`https://api.github.com/repos/<owner>/<repo>` も fetch.py で取る（JSON のまま保存される。2026-12-11 実測）。`created_at` を公開日、`pushed_at` を最終活動日、`archived` の真偽を保守状態として、map.md の原文表と保存確認に使う。GitHub のページ本文からは作成日が取れず公開日が「不明」になりやすいための手当てで、GitHub 以外の媒体には効かない。
- fetch.py で取れない場合（403・JavaScript 描画・Cloudflare 確認画面）のブラウザ取得は、上流の Playwright 節を適用せず、Muse のブラウザ道具（browser.open / browser.browse）で開く。得た本文はローカルファイルに書いて `ingest.py` で検証付きで取り込む（`--url` に元の URL を付ける）。`--no-sandbox` でローカルにブラウザを立てる真似はしない。
- どの道具で取ったものも、上流の検査（文字数・壁のページでないか）を通してから sources/ に置く。手元や内側の宛先へはブラウザでも取りに行かない、確認画面をすり抜ける細工はしない、という上流の境界はそのまま。

## fetch.py / watch.py / scholar.py の環境変数ルール（ユーザーの決定 2026-12-11、scholar.py は 2026-12-15 に追加）

- Muse の VM では外部ホスト名がすべて 198.18.x.x（予約帯域）に解決され、fetch.py / watch.py / scholar.py の内側宛先検査が全取得を止める。この環境でのみ、ユーザーの決定に基づき `IMOZURU_ALLOW_FAKE_IP=1` を付けてよい。これは 3.0.0 で追加された変数で、名前解決先が 198.18.0.0/15 の場合だけ許可し、宛先検査を全部外す `IMOZURU_ALLOW_PRIVATE=1` より狭い。ALLOW_PRIVATE は使わない。
- 付け方は**呼び出し単位の一時指定だけ**。コマンドの前に `IMOZURU_ALLOW_FAKE_IP=1 python3 .../fetch.py ...` の形で付け、シェルへ export して常駐させない。
- この読み替えは Muse の VM 内だけのもの。Mac 側（Codex CLI 等）では付けない。
- 次の縛りを守る: **IP を直接書いた URL、localhost、内側の名前（社内・家庭内向けホスト名）の URL は、fetch.py / watch.py に渡さない**（IP リテラルは FAKE_IP でも上流が通さない）。渡してよいのは、検索結果・収集済み資料・ユーザーの指定から得た公開ページの URL だけ。
- 上流 SKILL.md の境界（「エージェントが自分で設定しない」）との関係: 本項はユーザーが 2026-12-11 に明示的に決めた運用であり、この決定の範囲（Muse VM・呼び出し単位・上記の縛り）を超えて広げない。

## chain.py の運用注記（ユーザーの決定 2026-12-11）

- chain.py（OpenAlex）は、Muse VM の共有出口 IP の無料枠が枯れていると HTTP 429 で失敗する。枠が空いていれば使う、で割り切る。
- 429 になったら無理にリトライせず、上流 SKILL.md 自身の代替手順へ進む: 後ろへ（参考文献）は保存した本文を grep、前へ（被引用）と著者で追うは検索役で補う。429 だったことは log.md に理由つきで残す。
- chain.py は 429 で失敗しても終了コードが 0 のため、成否は終了コードではなく出力文で判定する（2026-12-11 実測）。
- chain.py の失敗時は、`--log` を付けても queries.jsonl に記録が残らない（2026-12-11 実測）。失敗の記録は log.md への記載で補う。
- API キーや支払い登録はしない（上流の方針）。chain.py へのキー対応のような上流改造もしない。

## 学術ツール（3.1.0）の運用注記

- scholar.py（学術DB横断検索）: APIキー類（IMOZURU_OPENALEX_API_KEY・IMOZURU_NCBI_API_KEY・IMOZURU_S2_API_KEY・IMOZURU_CINII_APPID）と IMOZURU_MAILTO は当環境では設定しない。キー登録なしの方針（chain.py の節）に従うもので、MAILTO は学術DBへ利用者のメールアドレスを連絡先として送るため、設定する場合はユーザーの判断を先に得る。未設定でも CiNii 以外のDBは検索でき、CiNii は自動でスキップされる（2026-12-15 実測：FAKE_IP なしでは宛先検査で停止、FAKE_IP 付きでは OpenAlex へ到達し、枠枯れ時は 429 の案内が出る）。
- access.py（本人契約ベースの論文取得）: `init-config` と `login` はユーザー専用操作で、エージェントは実行しない。ユーザーがトピック単位で事前にオプトインしていない限り `fetch` も実行しない（設定が無いトピックでは通信せず終了コード3で止まることを 2026-12-15 に実測）。APIキーやブラウザプロファイルの用意もユーザー側の作業であり、エージェントは値を見ない。
- IMOZURU_ALLOW_PRIVATE は scholar.py / access.py でも保護（https 強制・私有IP遮断）を緩めるため、従来どおり使わない。
- biblio.py（書誌出力・PRISMA-S・未取得キュー）: 外部通信は無く、そのまま使ってよい（2026-12-15 実測で queue / export が正常動作）。

## dashboard は使わない（ユーザーの決定 2026-12-11）

- dashboard.py の --serve（常駐配信）は使わない。静的生成（index.html 書き出し、--bundle）も当面は用意しない。調査の履歴を見返す必要が出たら、その時点で別途判断する。

## 環境の欠け（既知の制約）

- Muse VM には tesseract・yt-dlp・ax・pdfminer.six が無い（2026-12-11 実測。pdftotext・pdftoppm は有る）。そのため「文字層の無い PDF の OCR」と「YouTube 字幕」は fetch.py が理由を書いて FAIL する。FAIL したら理由をユーザーに伝える。黙って劣化させない。
- VM で取れない取得は Mac 側の fetch.py で代替できる（Mac には道具が揃っている）。ただし Mac を非対話 SSH で使うときは2つの指定が要る（2026-12-11 実測、パターンC で字幕取得に成功）：(1) `python3` は /usr/bin/python3（3.9.6）を指し、上流スクリプト（3.10+ 前提）が型注釈で落ちるため、`/opt/homebrew/bin/python3` を使う。(2) yt-dlp・tesseract 等は /opt/homebrew/bin にあるため、`PATH=/opt/homebrew/bin:$HOME/.local/bin:$PATH` を付けないと「無い」判定になる。Mac で取得した原文と fetch-log の行は、VM の話題フォルダへ移して一元管理する。
- watch モードは定期自動実行をせず、ユーザーが頼んだときだけ手動で回す（上流の方針どおり）。watch.py への IMOZURU_ALLOW_FAKE_IP の扱いは fetch.py と同じルール。

## log.md とメモリの橋渡し

- 調査の経過記録の正本は上流どおり話題フォルダの log.md。周ごとの探した内容・判断と理由・起動した検索役は、すべて log.md に残す。
- それとは別に、調査の開始時と終了時に、要点だけをこのサイドチャット（または作業中のチャット）の専用メモリへ写す: 話題名とフォルダのパス、問い、区切った理由、届かなかったもの、次に再開するときの手がかり。log.md の全文や原文の引用は写さない（二重管理を避け、メモリは再開の入口だけにする）。
- 「感覚と合った？」へのユーザーの答えは、上流どおり log.md の末尾に原文のまま残す。メモリへは「答えがあった」という事実と日付だけを写し、内容の言い換えはメモリにも書かない。

## 更新

- 本スキルはユーザーの自作カスタムスキルで、上流 imozuru の更新では上書きされない。上流の取り込み判断は GitHub上流リポジトリ更新通知（台帳）の運用に従い、取り込んだ場合は本スキルの読み替えが新しい上流 SKILL.md と食い違っていないか確認する。
- 上流本体（~/workspace/custom-skills/imozuru/）は無改造が原則。差分が要る場合は本スキル側に書く。

## 検証済みの範囲

- 2026-12-11: 上流 2.3.3 を ~/workspace/custom-skills/imozuru/ へ無改造コピーし、diff で一致を確認。試し運転の結果はラッパー試作の報告（同日）を参照。
- 2026-12-11: ラッパーを上流 3.0.0 のギア制に合わせて更新（ユーザーが文案要旨を承認）。route／deadends の記録、frontier.py の昇格判定、保存先の4層モデル、環境変数の IMOZURU_ALLOW_FAKE_IP=1 への切替、chain.py と検索ヒット JSON の運用注記2件を反映。
- 2026-12-11: Gear 1 実走評価（twitter-cli-tools）を受けて2件を反映（ユーザーが承認）。検索記録 JSON は検索役がファイルへ直接書き、親は書き写さず件数を照合する。GitHub リポジトリは API でも1本取り、日付と保守状態を埋める。
- 2026-12-11: テストパターンA・B・C（論文系／日本語・官庁／動画・PDF）を実施。Mac 側 fetch.py の指定方法（Homebrew の python3 と PATH）を環境の欠けの節へ反映（ユーザーが承認）。
- 2026-12-15: 上流 3.1.0（commit e908806）を取り込み。差分（SKILL.md・gear2.md・tools.md・_core.py・chain.py・dashboard.py の変更と access.py・biblio.py・scholar.py の新規追加）をコード監査し、問題なしを確認。新規3スクリプトの監査所見：access.py は fail-closed で資格情報は環境変数からのみ読み書き出さない、scholar.py の通信先は学術DB 7件に固定、biblio.py は外部通信なし、_core.py の差分は純粋な追加で URL 検証の弱体化なし。上流テスト 1,811 件中 1,802 件成功、失敗 9 件はすべて実行ビット検査で VM のファイルシステム由来（3.0.0 のときと同じ切り分け）。動作確認：access.py の未設定時停止（終了コード3）、biblio.py の queue / export、scholar.py の宛先検査と FAKE_IP 付き到達を実測。
