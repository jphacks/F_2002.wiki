# 基本的なテストの仕様について
## GetAll
  - 200: Success
  - 500: Server Error
## GetOne
  - 200: Success
  - 403: (if not Authorized) Prohibited
  - 404: Not Found
  - 500: Server Error
## Post
  - 201: Success Created
  - 400: Bad Request
  - 403: (if not Authorized) Prohibited
  - 500: Server Error 
## Put
  - 200: Success Changed 
  - 400: Bad Request
  - 403: (if not Authorized) Prohibited
  - 404: Not Found 
  - 500: Server Error  
## Delete 
  - 200: Success Deleted
  - 403: (if not Authorized) Prohibited
  - 404: Not Found 
  - 500: Server Error

# 本番環境上での仕様
## Users
### GET /users
- 200:  正常
- 500 : サーバーエラー
### GET /users/{user_id}
- 200: 正常
- 404: 異常：アカウントが存在しない
- 500: サーバーエラー
### POST /users
- 201: 正常
- 400: 異常：入力されたパラメータが不足しています
- 500: 異常：サーバーエラー
### PUT /users/{user_id}
- 200: 正常
- 400: 異常：入力されたパラメータが不足しています
- 404: 異常：アカウントが存在しません
- 500: サーバーエラー
### DELETE /users/{user_id}
- 200: 正常
- 400: 異常：何らかの理由ででーたが削除できませんでした
- 404: 異常：入力されたアカウントID が存在しませんでした
- 500: 異常：サーバーエラー
## Plant
### GET /plants
- 200:  正常
- 500 : サーバーエラー
### GET /plants/{plant_id}
- 200: 正常
- 404: 異常：アカウントが存在しない
- 500: サーバーエラー
### POST /plants
- 201: 正常
- 400: 異常：入力されたパラメータが不足しています
- 500: 異常：サーバーエラー
### PUT /plants/{plant_id}
- 200: 正常
- 400: 異常：入力されたパラメータが不足しています
- 404: 異常：アカウントが存在しません
- 500: サーバーエラー
### DELETE /plants/{plant_id}
- 200: 正常
- 400: 異常：何らかの理由ででーたが削除できませんでした
- 404: 異常：入力されたアカウントID が存在しませんでした
- 500: 異常：サーバーエラー

## Message
この部分についてはFirebase Realtime Database と連携するため、TDD 周りでどうなるかがまだわからない

### GET /messages
### GET /messages/{message_id}
### POST /messages
### PUT /messages/{message_id}
### DELETE /messages/{message_id}

## Admin
