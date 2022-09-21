# 測試 cognito api (endpoints)
###### tags: `cognito` `endpoints`


## 官方 api 文件
根據開發環境建立一支可被轉址的檔案
可依照 AWS 提供官方文件作為參考

* [使用者集區驗證與授權端點參考](https://docs.aws.amazon.com/zh_tw/cognito/latest/developerguide/cognito-userpools-server-contract-reference.html)
* [實作文章 cognito authentication](https://dev.to/jinlianwang/user-authentication-through-authorization-code-grant-type-using-aws-cognito-1f93)

## 測試 api
測試 api 檔案位置 \
https://github.com/eCrowdMedia/AWS/blob/feature/cognito_test/cognito-test/test-api.php

使用 `endpoint` 取回的 `access_token` 可以調用 `aws` 官方的 `CognitoIdentityProviderClient` 這個類別底下的 function，主要的差別在 `scope` 使用的差異

```=
scope = 'openid'  //endpoint
scope = 'aws.cognito.signin.user.admin' // SDK
```