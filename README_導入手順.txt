5択学習アプリ v4 更新ファイル

【収録ファイル】
index.html / app.js / style.css / sw.js / manifest.webmanifest / sample_questions.csv

【追加機能】
・復習予定の自動計算（1・3・7・14・30日を基本とし、自信度で短縮）
・今日の復習、苦手問題
・分野別正答率、復習予定数、習熟度
・直近35日の学習カレンダー
・模擬試験の出題数、制限時間、分野指定
・模擬試験中の見直しマーク
・回答ごとの自信度
・補足知識、関連キーワード
・問題横断検索
・回答履歴CSV出力

【Excel/CSVの列】
必須：id, category, question, choice1, choice2, choice3, choice4, choice5, answer
任意：subcategory, explanation, supplement, related
answerは正解選択肢の番号（1〜5）。
日本語見出し「補足」「補足知識」「関連キーワード」「キーワード」も利用できます。

【重要】
・IndexedDB名 quiz_pwa_db、バージョン1を維持しています。
・既存のquestions/answersストアを削除しません。
・既存回答履歴はconfidenceなしの「未記録」として扱います。
・既存の問題データも基本的なCSV列形式のまま読み込めます。
・更新前にGitHubの既存ファイルを置き換えるとPagesに公開されます。
・Service Workerはv4です。更新後はSafariでサイトを開いて再読み込みし、ホーム画面アプリも一度終了して再度開いてください。
