5択学習アプリ v5 更新ファイル

【v5の追加・改善】
・category＝科目、subcategory＝単元として管理（既存データ互換）
・CSV/Excelの列名「科目」「単元」に対応
・科目全体・単元別の学習、科目別・単元別の成績表示
・設定画面で選択肢ランダム化をON/OFF
・ランダム表示でも元の選択肢番号で正解判定・履歴保存
・模擬試験で科目・単元を指定
・起動時のDB接続エラーと画面描画エラーを分離
・Service Workerキャッシュをv5に更新

【問題データの列】
必須：id, category, question, choice1, choice2, choice3, choice4, choice5, answer
任意：subcategory, explanation, supplement, related
categoryは科目、subcategoryは単元です。日本語見出し「科目」「単元」も利用できます。answerは元の選択肢番号（1〜5）です。

【既存データの保護】
IndexedDB名 quiz_pwa_db、バージョン1を維持。既存の問題・回答履歴・設定を削除しません。

【更新】
同名ファイルをGitHubのmainブランチで置き換えてコミットしてください。公開後、Safariでサイトを開き直してください。
