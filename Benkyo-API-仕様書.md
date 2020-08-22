# API概要
## エンドポイント
本番環境: https://www.benkyo.example.co.jp/  
開発環境: https://www.benkyo.example.dev.co.jp/

## API 一覧

| PATH | 説明 | HTTPメソッド |
| ------------- | ------------- | ------------- |
| /authenticate | ログイン | POST |
| /authenticate | ログアウト | DELETE |
| /message | メッセージ投稿 | POST |
| /${message_id}/message | メッセージへのリプライ投稿 | POST |
| /${user_id}/messages | メッセージ一覧の取得 | GET |
| /${user_id}/timeline | タイムラインの取得 | GET |
| ・・・ | ・・・ | ・・・ |

# 共通エラーレスポンス
## 400
リクエストパラメータ不正など、API利用側になんらかの問題がある場合に返ります。
```
{
    "meta" : {
        "status" : 400,
        "errorCode" : "INVALID_PARAM",
        "errorMessage" : "開発者向けエラーメッセージ"
    }
}
```

## 401
クライアントが認証できない場合(APIアクセストークンが設定されていない場合など)に返ります。

```
{
    "meta" : {
        "status" : 401,
        "errorCode" : "NEED_LOGIN",
        "errorMessage" : "開発者向けエラーメッセージ"
    }
}
```

## 404
存在しないリソースへのアクセスを試みた場合に返ります。

```
{
    "meta" : {
        "status" : 404,
        "errorCode" : "NOT_FOUND",
        "errorMessage" : "開発者向けエラーメッセージ"
    }
}
```

## 500
サーバ側の問題で、アクセスが不可能な場合に返ります。

```
{
    "meta" : {
        "status" : 500,
        "errorCode" : "SYSTEM_ERROR",
        "errorMessage" : "開発者向けエラーメッセージ"
    }
}
```

## 503
メンテナンス状態など、アクセス制限中の場合に返ります。

```
{
    "meta" : {
        "status" : 503,
        "errorCode" : "MAINTENANCE",
        "errorMessage" : "開発者向けエラーメッセージ"
    }
}
```

# POST /authenticate
## リクエストパラメータ
| パラメータ名 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| username | String | ○ | ユーザー名 or メールアドレス |
| password | String | ○ | パスワード |

## レスポンス
```
{
  "meta": {
    "status": 200
  }
}
```

# DELETE /authenticate
## リクエストパラメータ
なし

## レスポンス
```
{
  "meta": {
    "status": 200
  }
}
```

# POST /message
## リクエストパラメータ

| パラメータ名 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| message | String | ○ | 投稿メッセージ |
| file | file |   | 添付ファイル（jpg/png画像に対応） |

## レスポンス
```
{
  "meta": {
    "status": 200
  },
  "data": [
    {
      "user_id": "12345"
      "message_id": "1234567890",
      "content": "おはよう！",
      "post_date": "2020/08/27 9:00:00 JST",
	　　"attachment_mime": "image/png",
      "attachment_url":"https://cdn.abc.com/7485ccd663185ffb8fe0b53807d87787"
    }
  ],
  "errors": [
  ]
}
```