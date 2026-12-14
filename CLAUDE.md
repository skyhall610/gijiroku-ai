# 議事録AI（gijiroku-ai）— 作業メモ

個人用の議事録・通話メモアプリ。Nottaのような使い方を、携帯（iPhone）中心で行う。
公開先：https://skyhall610.github.io/gijiroku-ai/ （GitHub Pages、main ブランチの直下）
持ち主：skyhall610。日本語で、専門用語を避けて説明すること。主な利用は携帯。

## ファイル
- index.html … アプリ本体（HTML・CSS・JSを1ファイルに収めている）
- sw.js … オフライン用のサービスワーカー。**index.html を変えたら CACHE の版数（gijiroku-ai-vN）を必ず1つ上げる**
- manifest.webmanifest / icon.svg / icon-180.png（iPhone用・角丸なし）/ icon-192.png / icon-512.png / icon-maskable.png
- 設定画面の一番下に版数「議事録AI vX.Y」を表示している。更新したら上げる（現在 v4.8）

## 仕組み
- 保存：端末内の IndexedDB（DB名 gijiroku-ai、ストア recs＝記録、audio＝音声Blob）。サーバーなし
- 設定：localStorage の gijiroku.settings
  - prov：AIの使い方。copy＝Claudeアプリに依頼文をコピー（無料・既定）／gemini＝Gemini無料枠／anthropic＝Claude API
  - key（Anthropic）、gkey（Gemini）、model、gmodel（既定 gemini-flash-latest）、txmode（tx＝Gemini 3.5 Transcribe／flash）、me（自分の名前）、audio（音声も保存）
- リアルタイム文字起こし：ブラウザの SpeechRecognition（ja-JP）。止まっても MediaRecorder の録音は続く
- 音声からの文字起こし：Gemini 3.5 Transcribe（話者の聞き分けあり、1回30分まで）。使えなければ通常のGeminiに自動で切り替え。長い音声は16kHzのWAVに変換して6分ごとに分割
- Gemini呼び出しの maxOutputTokens は最低2048（考える分も数えるため、小さいと返事が空になる。接続テストの max:10 で起きた）
- 話者名の推測：文字起こし後にAIが呼びかけ・自己紹介から名前を付け、同じ人を1人にまとめる
- 自動要約（v3.0）：録音の「終了」・音声からの文字起こし完了・テキスト取り込みのあと autoSum(id) が要約とToDoを作る。AIが自動（gemini／anthropic）のときだけ。copy（Claudeアプリ）ではダイアログを出さず「Geminiにすると自動」と案内。設定 SET.autosum（既定オン、#s-autosum）。summarize(id) は記録IDを受け取れる
- 通話メモ：文字起こしを貼るか話して入力 → AIで要約・合意事項・タスク（担当・期限・期限日付）
  - 携帯幅（640px以下、phone()）では「通話メモ」を押すと startCallRec()：kind:'call' の記録を作って録音画面を開き、すぐ録音開始。案件名と内容を話して「終了」→ 誤字修正 → 要約・タスク（案件はマスターから）。録音画面の「文字起こしを貼り付けて入力する →」（#r-paste）で従来の貼り付け画面へ。PCは従来どおり貼り付け画面
  - 通話の要約では contact（相手）も返させ、記録の相手が空なら入れる
- ホームの「録音」は押した瞬間に録音を開始する。携帯幅（640px以下）では v3.5 で入れ替え：上の大きいカードが「録音」（#b-rec、通話メモのカード #q-call は隠す）、下のタブバー中央の丸い赤ボタン（#b-rec2）が「通話メモ」（startCallRec）（同じタップで startRec を呼ぶ。マイク・音声認識の許可にはタップが必要なため）
- タスクタブ（v3.2で「ToDo」から改名。画面の文言はすべて「タスク」）：全記録のタスク（summary.actions）を期限別に集約。手入力は id「_inbox」の記録に入る
  - タスクの項目：t＝内容、c＝案件名（案件マスターの名前）、pr＝重要度（高・中・低、未設定は中扱い）、dd＝期限日付、d＝期限の言い方、w＝担当、x＝完了、cs＝AIが出したがマスターにない案件名の候補（「＋案件に登録」ボタン）、ad＝追加した日時（ミリ秒。v3.7〜。無い古いタスクは記録の作成日時 m.created で代用、手入力の古いものは表示なし）。「追加：12/12（土）」と表示し、登録順の並びにも使う
  - 並び替え（v3.6）：#td-s で 期限順（期限切れ・今日・これから・期限なしの見出し）／重要度順（高・中・低の見出し）／案件名順（案件ごとの見出し、未設定は最後）／追加日順（v4.7で「登録順」から改名。追加した日ごとの見出し「12/14（月）に追加」、追加日なしは最後）。#td-o で昇順・降順（ボタンに「近い順」「高い順」など意味も表示）。既定は 期限=昇順、重要度・登録=降順。localStorage gijiroku.tdsort に保存。完了は常に最後（30件まで）
  - 検索 #td-q：内容・案件・候補・担当・期限・重要度・記録名・相手・アポ・追加日（12/14・12月14日・2026-12-14 などの書き方）から（NFKC、空白無視）
  - 携帯幅ではタスクタブを開くと上の「録音」「取り込み」カード（.quick）を隠す（body[data-htab=todo]、v3.8）。記録タブで再表示
  - タスクの内容の書き換え（v4.4）：タスク画面と要約タブで文字（.tdx[data-edit]）を押すと textarea でその場編集（Enterで保存・Escで取消・元に戻す付き）。編集中は renderTodo を止める（tdEditing）
  - 手入力タスク（_inbox）の内容や期限を変えたら ibRekey() で古い札（t|dd）を delk に入れる。mergeInbox が t|dd で合わせるため、入れないと他の端末で古い方が復活して二重になる（期限変更でも起きていた）
  - アポ・連絡（v4.6）：タスクの ap:true。行の「📞」札で付け外し、追加欄のチェック #td-ap、絞り込みチップ「📞 アポ・連絡」（tdf='ap'）。AI要約は actions[].type が「アポ」なら ap を付ける
  - アポの通知（v4.6）：Web Push。鍵は gijiroku-data の push/vapid.json（公開鍵は index.html の VAPID_PUB）。端末の登録は設定「アポ・連絡の通知」→ push/subs/<端末ID>.json（{sub,me,dev}）。送り役は gijiroku-data の .github/workflows/remind.yml（cron 55 23,3,6 UTC＝日本 8:55/12:55/15:55）＋ push/remind.mjs：ap・未完了・期限が今日以前のタスクを1通にまとめて送る（担当が自分/空/登録時の名前のもの）。404/410 の登録は自動削除。「テスト通知を送る」は push/ping.json を書き換え→ push で Actions が MODE=test 実行。通知を押すと ?tab=todo&f=ap で開く（sw.js の push / notificationclick）。iPhoneはホーム画面のアイコンから開いたときだけ登録できる。Actions API は作業環境のプロキシで使えないため、動作確認は持ち主のテスト通知で行う
  - 絞り込み：すべて／自分の／重要度 高、案件の選択。重要度の札を押すと 高・中・低 を選ぶメニュー（#prm、prMenu()、v4.5）
- 案件マスター・用語集：id「_master」（kind:'master'）の記録に cases:[{n:案件名,a:[呼び方]}]、words:[言葉] を保存（同期は普通の記録と同じ、新しい方を採用）。recs() からは除外。
  編集は「案件・用語の登録」ダイアログ（タスクタブと設定から）。1行1案件、「案件名 = 呼び方、呼び方」
  - 要約のプロンプトに案件一覧と用語集を入れ、case／newCase／actions[].case／priority を返させる。matchCase()（NFKC・空白や記号・さん様を除いて比較、別名・部分一致が1件だけなら採用）で必ずマスターの名前にそろえる。合わなければ c='' と cs に候補。タスクの case が空のときだけ記録全体の case を使う。記録の案件は m.case
  - 案件の読み（v4.2）：cases[].y（ひらがな）。caseSorted() は y（無ければ名前）であいうえお順。読みの無い漢字名は fillReadings() がAI（textLLM）で付ける。登録済み60件の読みは手で入れた
  - 案件欄は入力＋候補リスト（v4.2、input.casein と共通の #cbx）。タスク追加欄 #td-c と各タスクの .tdc。名前・読み・呼び方の前方一致→部分一致で候補。resolveCase()：一致すればその案件、候補が残る途中の文字は決めずに元へ戻す、候補が無ければ commitCase() で新規登録。リスト内の「＋…を新しい案件として登録」でも登録。確定時に casepick イベント。絞り込み #td-fc も v4.8 で同じ入力＋候補（data-mode="filter"：先頭に「すべての案件」「案件：未設定」、新規登録なし、合わない文字は元に戻す、tdfc を直接変える）。どの案件欄も押した直後は全件を出し、文字を入れると絞る（_fresh）
  - glossary()：案件名・呼び方・登録した言葉・自分の名前（優先）＋過去の記録の相手・話者名・キーワード（2回以上出たもの）
- 誤字の修正（v3.2）：fixTypos(id)。録音の終了後（postRec→そのあと autoSum）、音声からの文字起こしのあと、通話メモをAIでまとめる前に実行。文字起こしを行番号付きで送り、用語集と文脈から聞き間違いだけを直させる（{"fix":[{i,x}]}、長さが大きく変わるものは採用しない）。「元に戻す」付き。文字起こしタブの「誤字を直す」でも実行。設定 SET.fix（既定オン）。textLLM()（Geminiキー or Claude API）が必要。
  ブラウザの音声認識（SpeechRecognition）や Gemini Transcribe には言葉のヒントを渡せないため、あとから直す方式
- 要約のコピー（v4.3）：要約タブの上に「要約をコピー」#sum-copy2、下に #sum-copy（どちらも sumText()＝記号なしの【題名】■見出し・中黒の文章、LINE・メール向け）と「記号付きでコピー」#sum-copymd（minutesMD＝Markdown、Notion向け）
- 録音中は画面を消さない（v3.4）：keepAwake()。startRec で navigator.wakeLock.request('screen')、stopTimer で解除、画面に戻ったら取り直す（R.wl）
- 更新：携帯は下に引っぱる、PCも含め画面右上の更新ボタン（歯車の左）でも可（録音中は無効）
- PCのホームは「録音（対面）」#b-rec と「オンライン会議」#b-online の2つ（v3.9、startMeet(online)）。#b-online は canSysRec()（getDisplayMedia あり・指が主の画面でない）のときだけ表示、携帯では非表示。オンラインは m.online=true・題名「オンライン会議 …」で、押した瞬間に画面共有の確認が出て録音開始
  - 録音画面のチェックは記録ごと（m.online）。openRec では m.online、無ければ SET.sys。録音中は変えられず、一時停止中にチェック→●で途中からオンラインに切り替え可
  - 音声の区切り m.audio[] に d（秒）を保存。音声から文字起こしすると、音声の無い時間帯の発言（切り替え前の対面部分など）は残して合わせる。話者IDは 'v<時刻>_<n>' で前の文字起こしとぶつからない
- PCのオンライン会議：録音画面の「オンライン会議の相手の声も録る」をオンにすると、● で getDisplayMedia（画面＋システム音声）を求め、マイクと混ぜて MediaRecorder で録音。相手の声はリアルタイムには文字にならないので、終了時に音声から文字起こし（Geminiキーが必要）。設定は SET.sys
- PCでの使い方：Edge/Chrome で公開先を開き「アプリとしてインストール」。Claudeとは無関係に単独で動く（会社PCは「組織が管理」でインストール不可の場合あり→タブのまま使う）
- 携帯とPCの同期（v2.7）：非公開リポジトリ skyhall610/gijiroku-data の records/<id>.json に1記録1ファイルで保存（GitHub Contents API、fine-grained トークンを各端末の設定に保存：SET.ghtok / SET.ghrepo / SET.ghon）。
  同期状態は localStorage の gijiroku.sync（shas＝最後に見たファイルのsha、upd＝最後に同期した更新時刻、del＝送る削除）。
  手順：一覧取得→shaが変わったものを取り込み（新しい方を採用）→削除は {deleted:true} のファイルで伝える→この端末で変わったものを送信。送信が409/422なら次の回で取り込んでから送る。
  手入力ToDo（_inbox）は両端末の分を合わせる（削除したものは delk に記録）。音声は同期しない（録音した端末だけで再生・文字起こし）。録音中は同期しない

## これまでの経緯（2026年12月10〜12日のチャットより）
- 最初は Claude のアーティファクト版（Claude内で動く版）を作成 → 左上の×を消したい・Claudeに依存したくない、との希望で、GitHub Pages の独立版（このリポジトリ）に移行
- AIは無料で使いたい希望 → 既定は「Claudeアプリでまとめる」（依頼文をコピーして貼り付け）。音声の文字起こしはGemini無料枠
- 主な利用は携帯（iPhone）。移動中の電話を録音してメモとToDoを残したい
- PCではEdgeを使用（会社PCで「組織が管理」→アプリとしてのインストールが出ない場合あり）。リモート会議（Zoom・Teams）でも使いたい
- ロック画面のウィジェットには置けない（Webアプリのため）→ ボイスメモで録音して取り込む方法を案内済み

## 今の状況・次にやること
- 同期（v2.7〜2.8）：gijiroku-data（非公開）と同期用キー（期限なし・gijiroku-dataのContentsのみ読み書き）を作成済み。**PCでは接続OK**。
  **携帯ではキーの移し替えで1文字違ったらしく401**。PCの設定画面の「表示」からキーをコピー→LINEのKeepメモやメールで携帯に送って貼る方法を案内中。
  うまくいかなければ「PCに出したQRコードを携帯で読み取ってキーを設定する機能」を作る案を提示済み（未実装）
- 以前のスクリーンショットにキーの一部が写った → 同期がつながったあとでキーを作り直すよう案内済み（作り直す場合は携帯・PC両方に貼り直し）
- kintone連携の相談あり（未着手・保留）：方法A＝中継（GASなど）経由でkintoneアプリにToDo・議事録を送る／方法B＝kintoneプラグインとして作り直す（kintone.plugin.app.proxy でGeminiを呼ぶ、データがkintoneに集まりPC・携帯で共有）。
  進める前に、対象アプリ名と項目・契約コース・管理者権限・主な利用端末・共有範囲を聞く
- 録音画面の「● 続きを録音」は、まだ●を押して開始する形（ホームの「録音」は押した瞬間に開始）。変更希望があれば対応

## 作業の進め方
- 変更したら：index.html の版数表示と sw.js の CACHE を上げる → Playwright で確認 → main に push（GitHub Pages に1〜2分で反映）→ 持ち主には「右上の更新ボタンで反映」と伝える
- 持ち主はPC・携帯の操作に不慣れな面がある。手順は画面の文言どおりに、1ステップずつ。秘密のキーはチャットに貼らないよう案内する

- 検索欄（#q・#t-q・#td-q）は autocomplete="off"。Edgeの自動入力で「はる」などが入る問題があったため、自分で触っていない欄に入った文字は消す（v4.0）
- 原因はEdgeのパスワード保存（キー欄が type=password だったため、検索欄をユーザー名として「はる」を保存・自動入力）。v4.1でキー欄（#s-key・#s-gkey2・#g-tok）を type=text＋class="secret"（-webkit-text-security:disc で伏せ字、.shown で表示）に変更し、パスワード保存の対象から外した

## データの取り込み記録
- 2026-12-13：Notion「営業タスク」（collection://cec56aa0-5dec-4611-a36f-63dff0e27d3a）の未完了88件を、gijiroku-data の records/_inbox.json に直接追加（同期で各端末に入る）。
  対応：タスク名→t、取引先→案件（マスターに合えば c、合わなければ cs＝登録候補）、重要度→pr（空は中）、期限→dd、作成日→ad、Notionのページ→nurl。完了済み91件は入れていない。Notion側は変更していない
- 同日：取引先の表記をそろえて案件マスターに58件登録（短い呼び名を案件名、正式名称は呼び方に）。メーカー担当者が取引先のタスクはタスク名の施設を案件に。「シニアビレッジ」は若久シニアビレッジの呼び方として扱った。案件なしは「価格改定/未着手先確認」「松村さんへ…」の2件

## 保留中
- Notion「営業タスク」への自動追加。コードは index.html にあり、NOTION_ON=false で無効、設定の欄（#s-notion）は hidden。
  Google Apps Script の中継経由（Notionはブラウザから直接書き込めないため）。営業タスクの列：タスク名・期限・相手・取引先・内容・メモ・種類・区分・入力元・完了 など

## できないこと（説明済み）
- 通話そのものの録音（iPhoneの制限）。iPhoneの通話録音やボイスメモの音声ファイルを「取り込み」で読み込む
- 画面を閉じた後の録音継続。携帯ではボイスメモで録音して取り込むのが確実

## 確認のしかた
ローカルで `python3 -m http.server` で開き、Playwright（スマホ幅 390×844）で操作して確認する。
外部API（Anthropic / Gemini）はルートを差し替えて模擬応答で確認する。
