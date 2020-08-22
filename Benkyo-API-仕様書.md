# API概要
## エンドポイント
本番環境: https://www.benkyo.example.co.jp/
開発環境: https://www.benkyo.example.dev.co.jp/

## API 一覧

| PATH | 説明 | HTTP | メソッド |
| ------------- | ------------- |
| /authenticate | ログイン | POST |
| /authenticate | ログアウト | DELETE |
| /message | メッセージ投稿 | POST |
| /${message_id}/message | メッセージへのリプライ投稿 | POST |
| /${user_id}/messages | メッセージ一覧の取得 | GET |
| /${user_id}/timeline | タイムラインの取得 | GET |
| ・・・ | ・・・ | ・・・ |
