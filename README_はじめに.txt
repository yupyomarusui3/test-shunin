# 5択学習アプリ（初期版）

## iPhoneだけで公開する手順
1. iPhoneのSafariで https://github.com/ を開き、アカウントを作成またはログインします。
2. 新しいPublicリポジトリを作成します（例：my-quiz-app）。
3. このZIPをiPhoneの「ファイル」アプリで展開します。
4. GitHubのリポジトリ画面で Add file → Upload files を選び、展開したファイル5点（index.html / style.css / app.js / sw.js / manifest.webmanifest / sample_questions.csv）をアップロードしてCommitします。
5. リポジトリの Settings → Pages → Build and deployment で Deploy from a branch、Branchをmain、フォルダを/(root)にしてSaveします。
6. 公開URLが表示されたらSafariで開き、共有メニューからホーム画面に追加します。

## 問題CSVの列
id, category, subcategory, question, choice1, choice2, choice3, choice4, choice5, answer, explanation

- answerは正解の選択肢番号（1〜5）
- 文字コードはUTF-8推奨
- 1行目はヘッダー
- 既存IDは上書き、新規IDは追加
- Excel（.xlsx）はSheetJSをCDNから読み込みます。初回のExcel取り込み時はインターネット接続が必要です。CSVはオフラインでも取り込みできます。

## 注意
- 初期版は端末内（IndexedDB）にデータを保存します。ブラウザデータ削除で消える可能性があるため、定期的にJSONバックアップを保存してください。
- GitHub Pagesに問題本文や参考書データをアップロードしないでください。問題はアプリ内から端末へ読み込んでください。
- この初期版は1台の端末での利用を想定し、自動同期・複数ユーザー機能はありません。
