# 議事録AI（gijiroku-ai）— 作業メモ

個人用の議事録・通話メモアプリ。Nottaのような使い方を、携帯（iPhone）中心で行う。
公開先：https://skyhall610.github.io/gijiroku-ai/ （GitHub Pages、main ブランチの直下）
持ち主：skyhall610。日本語で、専門用語を避けて説明すること。主な利用は携帯。

## ファイル
- index.html … アプリ本体（HTML・CSS・JSを1ファイルに収めている）
- sw.js … オフライン用のサービスワーカー。**index.html を変えたら CACHE の版数（gijiroku-ai-vN）を必ず1つ上げる**
- manifest.webmanifest / icon.svg / icon-180.png（iPhone用・角丸なし）/ icon-192.png / icon-512.png / icon-maskable.png
- 設定画面の一番下に版数「議事録AI vX.Y」を表示している。更新したら上げる（現在 v3.1）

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
- 通話メモ：文字起こしを貼るか話して入力 → AIで要約・合意事項・ToDo（担当・期限・期限日付）
- ホームの「録音」は押した瞬間に録音を開始する。携帯幅（640px以下）では上の「録音」カードを隠し、下のタブバー中央の丸い赤ボタン（#b-rec2、記録とToDoの間）から録音する（同じタップで startRec を呼ぶ。マイク・音声認識の許可にはタップが必要なため）
- ToDoタブ：全記録のToDoを期限別に集約。手入力のToDoは id「_inbox」の記録に入る
- 更新：携帯は下に引っぱる、PCも含め画面右上の更新ボタン（歯車の左）でも可（録音中は無効）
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

## 保留中
- Notion「営業タスク」への自動追加。コードは index.html にあり、NOTION_ON=false で無効、設定の欄（#s-notion）は hidden。
  Google Apps Script の中継経由（Notionはブラウザから直接書き込めないため）。営業タスクの列：タスク名・期限・相手・取引先・内容・メモ・種類・区分・入力元・完了 など

## できないこと（説明済み）
- 通話そのものの録音（iPhoneの制限）。iPhoneの通話録音やボイスメモの音声ファイルを「取り込み」で読み込む
- 画面を閉じた後の録音継続。携帯ではボイスメモで録音して取り込むのが確実

## 確認のしかた
ローカルで `python3 -m http.server` で開き、Playwright（スマホ幅 390×844）で操作して確認する。
外部API（Anthropic / Gemini）はルートを差し替えて模擬応答で確認する。
