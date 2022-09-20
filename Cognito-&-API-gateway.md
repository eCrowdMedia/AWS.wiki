[TOC]
###### tags: `cognito`, `api gateway`

# AWS Cognito

## 建立教學
* 參考官方git 說明 [aws-samples/amazon-cognito-and-api-gateway-based-machine-to-machine-authorization-using-aws-cdk](https://github.com/aws-samples/amazon-cognito-and-api-gateway-based-machine-to-machine-authorization-using-aws-cdk)
* user pool 官方指南 [配置使用者集區應用程式用戶端。](https://docs.aws.amazon.com/zh_tw/cognito/latest/developerguide/cognito-user-pools-app-idp-settings.html)
* youtube - [Securing AWS API Gateway using AWS Cognito OAuth2 Scopes](https://www.youtube.com/watch?v=MxECWDI8mQI)

## 設定頁面
* Domain name (可取得 `$DOMAIN_NAME`)
* App client (可取得 `$CLIENT_ID`，`$CLIENT_SECRETE`)
* Resource servers & Scopes
* App client settings (在此設定 grant_type=client_credentials)

# AWS API Gateway
## 建立教學
* 建立 `api gateway`，官方文件 [教學課程：建置具有非 HTTP 代理整合的 REST API](https://docs.aws.amazon.com/zh_tw/apigateway/latest/developerguide/api-gateway-create-api-step-by-step.html)
* 設定`cognito`到`api gateway` [整合 REST API 與 Amazon Cognito 使用者集區](https://docs.aws.amazon.com/zh_tw/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)

## 設定頁面

透過官方教學，建立好 `Resource` 跟 `GET`、`POST`後，依照下面流程調整設定
* 在 `Integration Request` 定義成 `Mock`
* 在 `Integration Response` 的 `Mapping Templates` 建立一個 `Content-Type`，名為 `application/json`
* 點擊建立好的 `application/json` 在畫面右邊畫面增加回傳值
    ```=json
    {
        "message":"hello"
    }
    ```
    ![](https://i.imgur.com/H6c6XAQ.png)
* 在 `Depoly API` 之後，基本上能看見剛剛調整完的回傳訊息
    ![](https://i.imgur.com/aTzk52n.png)


# 測試 token
## CURL測試

官方使用
```
curl -X POST --user $CLIENT_ID:$CLIENT_SECRETE $DOMAIN_NAME/oauth2/token?grant_type=client_credentials -H "Content-Type: application/x-www-form-urlencoded"
```
實際使用
```
curl -d grant_type=client_credentials -X POST --user $CLIENT_ID:$CLIENT_SECRETE $DOMAIN_NAME/oauth2/token -H "Content-Type: application/x-www-form-urlencoded"
```
:::warning
官方定義必須使用 `Content-Type: application/x-www-form-urlencoded`
:::

* 如何取得 `$CLIENT_ID`，官方說明 [配置使用者集區應用程式用戶端。](https://docs.aws.amazon.com/zh_tw/cognito/latest/developerguide/user-pool-settings-client-apps.html)

## POSTMAN測試
*  建立一個 request，將已經 Depoly 的 api 網址貼上
*  選擇頁籤`Authorization`，`type`選 `oauth2.0`
*  點 `get new access token` 按鈕，在彈出的視窗裡，輸入以下欄位
    *  **token name** //只在 postman 使用，自定義
    *  **access token url** //cognito 的 domain name
    *  **client id** //cognito 的 app client
    *  **client secret** //cognito 的 app client
    *  **scope(optional)** //cognito 的 resources servers
    *  **grant type** //cognito 的 app client settings
*  按下 `request token` 就會建立一個記錄並取得由 `cognito` 得到的 `access_token`
*  若要使用，按下 `use token`的按鈕，就會帶到這個 `request` 的`headers` 裡

## 補充說明

在透過 `endpoints` 的方式做串接前，必需要設定的部份

在 `App client list` 所建立的 `app client` 資訊當中，有一項 `Hosted UI` 當中的參數要設定成下圖

![](https://i.imgur.com/YKuPHFT.png)
