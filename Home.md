Welcome to the depart2019 wiki!

## api仕様
### 共通
/api/v1/以下が呼び出せる

### memo 
ログイン状態やアクセス元のユーザはCookie情報から判断する

### POST /api/v1/user/signup
params

|key|val|
|-|-|
|id|user id|
|pass|user password|

### POST /api/v1/user/login
params

|key|val|
|-|-|
|id|user id|
|pass|user password|

### GET /api/v1/user/logout

### DELETE /api/v1/user/{userid}
