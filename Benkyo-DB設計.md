# 概要
- データベースの種類：PostgreSQL  
- ホスト、ポート：ec2-12-345-67-89.compute-1.amazonaws.com:5432  
- データベース名：benkyo  
- ユーザー名：benkyo

# ER図
![image](https://user-images.githubusercontent.com/5752457/90965334-362f8280-e502-11ea-99b8-65661b5df2b8.png)

# テーブル
## user
ユーザー情報を管理（プロフィール情報を除く）

| カラム名 | 型 | 必須 | 説明 | 補足 |
| --- | --- | --- | --- | --- |
| user_id | INT | ○ | ユーザーID | PK, AUTO_INCREMENT |
| email | VARCHAR(256) | ○ | メールアドレス。ログイン時にユーザー名の代わりにも使用。 |  |
| username | VARCHAR(30) | ○ | 識別しやすい半角英数字のユーザー名。リプライなどに利用。 |  |
| authentication_hash | VARCHAR(256) | ○ | 認証用のハッシュ文字列 |  |
| last_logined_at | TIMESTAMP | ○ | 最終ログイン日時 |  |
| created_at | TIMESTAMP | ○ | ユーザー登録日 |  |
| deleted_at | TIMESTAMP | ○ | ユーザー退会日 | 退会から180で物理削除 |

## message
投稿されたメッセージを管理

| カラム名 | 型 | 必須 | 説明 | 補足 |
| --- | --- | --- | --- | --- |
| message_id | BIGINT | ○ | メッセージID | PK, AUTO_INCREMENT | 
| user_id | INT | ○ | ユーザーID | FOREIGN KEY |
| parent_id | BIGINT |  | リプライ元のメッセージID | FOREIGN KEY |
| attachment_mime | VARCHAR(20) |  | 添付ファイルのMIMETYPE |  |
| attachment_url | VARCHAR(256) | ○ | 添付ファイルのURL |  |
| created_at | TIMESTAMP | ○ | メッセージ投稿日 |  |
| deleted_at | TIMESTAMP | ○ | メッセージ削除日 |  |
