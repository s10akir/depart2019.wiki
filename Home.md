Welcome to the depart2019 wiki!

## api仕様
### 共通
/api/v1/以下が呼び出せる

### memo 
ログイン状態やアクセス元のユーザはCookie情報から判断する

## user api
一般ユーザに関する操作を行うAPI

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


## store api
店舗に関する操作を行うAPI

### GET /api/v1/store/store.id

### POST /api/v1/sotre/signup

### DELETE /api/v1/store/store.id

### POST /api/v1/store/login

### GET /api/v1/store/logout

### POST /api/v1/store/search


## item api
商品の操作を行うAPI

### GET /api/v1/item/item.id

### POST /api/v1/item/create

### PUT /api/v1/item/item.id

### DELETE /api/v1/item/item.id

### POST /api/v1/item/search


## fav api
商品のお気に入り操作を行うAPI

### GET /api/v1/fav/all

### POST /api/v1/fav/add'

### DELETE /api/v1/fav/fav.id
