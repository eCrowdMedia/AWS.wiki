# 測試 cognito api
###### tags: `cognito` `api gateway`

## 開發環境
### 建立一支api
1. swagger 建立一條 api 資訊，路徑
    ```=
    Docker-Galao/src/Galao/applications/store/views/pages/api/yaml/store_v3.php
    ```
2. 建立一條路由，參考其他 api 定義名稱，路徑
    ```=
    Docker-Galao/src/Galao/applications/store/config/routes.php
    ```
3. 建立一個實際檔案，要與路由對應正確，api 預設路由
    ```=
    Docker-Galao/src/Galao/applications/api/controllers/[api名稱].php
    ```
4. 使用 postman 打 api，先設定 `oauth2` 的必要參數

| 欄位名 | 輸入值 | 
| -------- | -------- | 
| Grant Type |  `Authorization Code` |
| Callback url |`https://localhost.readmoo/api/doc/index/store/oauth2-redirect.html`  |
| Auth URL | `https://member.localhost.readmoo/oauth` |
| Access Token URL | `https://member.localhost.readmoo/oauth/access_token` |
| Clinet ID |  `9bcebd0f2afc70c536cc687580947f98` |
| Client Secrect |  `14fe2cb3ac52841b3d8b792336c71605` |
| Scope |  `me` |
| Client Authentication | `Send as Basic Auth header` |

    
### 順序圖
前提：已能通過本機 access_token 的 api
![](https://i.imgur.com/Lx1izNT.png)

打 api gateway 的 api 可以不設定回傳值，curl 會回傳 `true`

### 測試程式
https://github.com/eCrowdMedia/AWS/tree/feature/cognito_test/cognito-test