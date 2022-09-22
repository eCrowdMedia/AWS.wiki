# 測試 cognito api (SDK)
###### tags: `cognito` `SDK`


## 前置說明
1. 開發環境必須要透過 `composer` 安裝 `aws/aws-sdk-php`
    參見 https://github.com/aws/aws-sdk-php
    
2. 下列將是使用 `SDK` 串接的要參數
* **由 User Pool 建立取得**
    * Client ID
    * Client Secret
    * User Pool ID
    * USERNAME (要驗證的帳號，可在 控制台 或 自行 新增)
    * PASSWORD (要驗證的密碼，可在 控制台 或 自行 新增)
* **由 Identity Pool 建立取得**
    * Identity Pool ID
* **由 IAM 取得** [這裡](https://us-east-1.console.aws.amazon.com/iam/home?region=ap-northeast-1#/security_credentials)
    * Access Key
    * Access Secret
* region ( default：ap-northeast-1 )
* version ( default：latest | 2014-06-30 )

## 建立 Identity Pool
* 要先確保已經建立好 `user pool`，在建立 `identity pool` 時會需要
    * User Pool ID
    * App Client ID
    都是要由 `user pool` 取得
    
* 開發帳號需要能有足夠的權限建立 `role`，以便設定驗證
![](https://i.imgur.com/H11Q78X.png)

## 程式說明
* 測試程式位置

https://github.com/eCrowdMedia/AWS/blob/feature/cognito_test/cognito-test/test-api-sdk.php

### 取得身份驗證
Class：**CognitoIdentityProviderClient**

SDK function：**adminInitiateAuth()**
```=php
'AuthFlow' => 'ADMIN_NO_SRP_AUTH', // REQUIRED
'AuthParameters' => [
    "USERNAME" => $username,
    "PASSWORD" => $password,
    "SECRET_HASH" => base64_encode(hash_hmac(
        'sha256',
        $username. $this->client_id,
        $this->client_secret,
        true
    ))
],
'ClientId' => $this->client_id, // REQUIRED
'UserPoolId' => $this->user_pool_id, // REQUIRED
```
**AuthFlow**：是由 `User Pool` 當中 `App Clinet` 可設定

**SECRET_HASH**：在 `User Pool` 建立時有勾選 `Client secret` 就必須加入此參數

### 回傳內容(官方)
```=
[
    'AuthenticationResult' => [
        'AccessToken' => '<string>',
        'ExpiresIn' => <integer>,
        'IdToken' => '<string>',
        'NewDeviceMetadata' => [
            'DeviceGroupKey' => '<string>',
            'DeviceKey' => '<string>',
        ],
        'RefreshToken' => '<string>',
        'TokenType' => '<string>',
    ],
    'ChallengeName' => 'SMS_MFA|SOFTWARE_TOKEN_MFA|SELECT_MFA_TYPE|MFA_SETUP|PASSWORD_VERIFIER|CUSTOM_CHALLENGE|DEVICE_SRP_AUTH|DEVICE_PASSWORD_VERIFIER|ADMIN_NO_SRP_AUTH|NEW_PASSWORD_REQUIRED',
    'ChallengeParameters' => ['<string>', ...],
    'Session' => '<string>',
]
```
### 測試時實際回傳
```=
Aws\Result Object
(
    [data:Aws\Result:private] => Array
        (
            [ChallengeParameters] => Array
                (
                )

            [AuthenticationResult] => Array
                (
                    [AccessToken] => eyJraWQiOiJ2TWNsKzEwczhBY3FZMm9URmVGUVh1dmNBcCtuT3JUM1gxcHlneFU1a1BRPSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiI2ZWZhYWYyNy0wYzNkLTRkMDQtYWM0ZS05OTc1NDlhZDVlOWMiLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAuYXAtbm9ydGhlYXN0LTEuYW1hem9uYXdzLmNvbVwvYXAtbm9ydGhlYXN0LTFfWVVNUnpuVzMzIiwiY2xpZW50X2lkIjoiMm1nNm1zdmE4ZTdyNzFqbWgxNnJvZDM4Y2oiLCJvcmlnaW5fanRpIjoiM2UwNDFhNjgtMjZmZC00MDFmLWJiYmQtZGY3YTEzNmI3ZGQ0IiwiZXZlbnRfaWQiOiIyZTUyOTNlYi05MmE3LTQyOTAtYjdhNC1jZDM1M2QxNmU1ODkiLCJ0b2tlbl91c2UiOiJhY2Nlc3MiLCJzY29wZSI6ImF3cy5jb2duaXRvLnNpZ25pbi51c2VyLmFkbWluIiwiYXV0aF90aW1lIjoxNjYzODEwNzI3LCJleHAiOjE2NjM4OTcxMjcsImlhdCI6MTY2MzgxMDcyNywianRpIjoiYjQ5MzAwNjctM2NiYi00ZmJmLTg4ODUtZWNiZTdjMjZlMGRmIiwidXNlcm5hbWUiOiJsaWFuZ3l1In0.mfpZmfxYDeeJxwnSMVhhcZoFBUvi1nhkxYC4LfVy9Sg6aPhXCm8-zzIy0f6m71QeZHppn0k_3v6KYaEdy-qrNpO5qntrRCyY_3ClVDRiJdNyUjJi2UNioy-eY21Wab1StaFHxfeiVnRQNfdk4nxTw4_dqQYTgHGJu4jnQZEwYW9qX5b_zJ3oARp3sNMvURMBcSuvvkLJX70WL5hECv2kVTn_WyPpH7-gnISAJgjuLlEjQutqk_MKCxeBzbtsUWgw7Dxzz9SPTEf_Yy7BEiE_Cg6xn3VDlEdVc1wuJFKEAHlj-Sog98OueKm6UhF0-xbocLPjaCp52OKViRvt7nd39g
                    [ExpiresIn] => 86400
                    [TokenType] => Bearer
                    [RefreshToken] => eyJjdHkiOiJKV1QiLCJlbmMiOiJBMjU2R0NNIiwiYWxnIjoiUlNBLU9BRVAifQ.bdqpj_0PLu1kb48Uf7ZFlCl1LWmAa7mLriAf17rlWaDtG3cvl9CJ-wUqniq3ySmySTV_HwiKjtnaZjSmcH9Z9HDFX-CMzHRXO6iUcMcvVaFi_NKQhEFXaoLGrojDSLvHYQtcb-mb-hYnTsmnAHHgFRWesmPMAXtRlwVPvwXA67zMmtqqMSJh2b3sWkBC40xYLbMNUtNT30KnblMdFdYDfKXAghI4bl7TpBj3kANlBRdfO9SdHO2vr1MO4xJhe7hXnmkeOjsUvVoHSZhpPJBeV3Y1GwnT0ScMmqzw1EqFFCMM9igE-J1t5rtzY0BHKOYPqfZ5F3-Ung5X85YHq8H1UA._Rk-gbJW5AO_F1BG.tLxOqfLccjMynAktkrZHWQJS_Cy0mCli2-xdSlTrB_xCvgeTnVxYyCaFjYAm8IA13XJXuavYyCorWlrWllmIoynLiKf7VDJO3t1rt3Jc9YQSBnYxAdzWNT0gdsEkao0FgJT8LNs6eT99fCa0_0u78-JuNN_1nKMfGcpqZpU82jE5Y5sKFVB6K4dRpYdjxkYFUz6sLCL1Qs7l5khT1j9XnQaOs4DJPZFZ7pt-ELfi7s2tBaNp5HXAspLG5v28rR5ly3HNm5mi1GTexlk0B_xrxxhF9kd_aGTg0Zn76a3I1E0N9g70qUjKfbn8XKv5n9N-4tBGc9kBJgL7P1eDQPXVd7h-BhWBFuLU_1TYI-7U2XupVJbB0hJ62Rp5SzCZffG-_Y_9XqtDzETSkDhVKvOWnqIFSt7KsWrawo8sS0GTfzrkj4tHQRvJvye4A212Qv4tvgr_dv0KqIQtNGQ5P-oOk2DQsTgz1J4ggWrJfuxfkjMxEA-UHgaxbV5dYi7VnpkSQX3Lmq3Qhv_gggQ27E53fYyWB2xFEIokDA_AcBb_qV0EfOBjQffgeLurB1SDzMKgYhZ308scjrPlo4S64X6gAOJkSIHXV8JImMhPUo5F3SDpl3INTlo79AwkIXAhoHQgnvPyQSHl7yNf7tq_3YDzs0o-Fl4Gzh52FUZtv6LJNTLWS0o1emyzEIhriA3oA6ep5Ek9iq10-sHVmkhbW3OsGegxaVcenDg8vVnS7dLIZy7O3By5QgZao0bx3tO3emv4XJt0QJCi11C-BaCm2V2vYtL13ihiluktS0whbKs5N2-b9UmWpCI14Hz6iac_7HAwkTG3HkBm5jf94MHTUV6atVWw1FF4k-_GqYNy3DNywMgF2kPkbYjJvAJu3k4y0_w1c4c0IPokvdweSYMguLUejYge_PJrE2kNwbKPOeJ4BTP7DdjapCYUnGFsuN_rpNRat6OOZoNXbsdZDwkvN83R0dh7PuAIn6ZWUs5AloNNph9bsOu69ges0GfYdzYtN3czx1Bfhs3vQtVx-1HB5Rd1F6k4LI9TlapA15_46FxdtRx0mffCMrEFvGNRxojef3XxTB0ZkNTYbOFxiwN1Y69AZo1DHqCRvLIcmZBc-vkLy2Qggk_1fGyOf0m3mktE00UAk_FxyBuIO-3FRE6OXnU5qZ_OtVFoiuziQv5_iHBLJHg95KPI_xe42bS66Y1OM7ru4-VGVrmV0RUbUX-Z9PXQcSy2eDnHzlj_uCLVH7zAwRRn8kmd0V2kH1VAnVapr82WLKjU4r5RWCxYWQiYh9gIywzb.EZgtUK6--qHklRRIoVUkyQ
                    [IdToken] => eyJraWQiOiJSeDc2cUZGZHFWUjhkc3B5V2hcL2dTdzZNUFVMR1VjN0ptSmRaSTVNeUVTbz0iLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI2ZWZhYWYyNy0wYzNkLTRkMDQtYWM0ZS05OTc1NDlhZDVlOWMiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiaXNzIjoiaHR0cHM6XC9cL2NvZ25pdG8taWRwLmFwLW5vcnRoZWFzdC0xLmFtYXpvbmF3cy5jb21cL2FwLW5vcnRoZWFzdC0xX1lVTVJ6blczMyIsImNvZ25pdG86dXNlcm5hbWUiOiJsaWFuZ3l1Iiwib3JpZ2luX2p0aSI6IjNlMDQxYTY4LTI2ZmQtNDAxZi1iYmJkLWRmN2ExMzZiN2RkNCIsImF1ZCI6IjJtZzZtc3ZhOGU3cjcxam1oMTZyb2QzOGNqIiwiZXZlbnRfaWQiOiIyZTUyOTNlYi05MmE3LTQyOTAtYjdhNC1jZDM1M2QxNmU1ODkiLCJ0b2tlbl91c2UiOiJpZCIsImF1dGhfdGltZSI6MTY2MzgxMDcyNywiZXhwIjoxNjYzODk3MTI3LCJpYXQiOjE2NjM4MTA3MjcsImp0aSI6ImY2YWE3Y2NlLTQ0M2EtNGUzZC04YTBiLTIzZDgyYjI4ZTJhMiIsImVtYWlsIjoibGlhbmd5dUBlY3Jvd2RtZWRpYS5jb20ifQ.WPhbhGe3zwgIzLQ5Lo3Rf7FjCM7qvQKh1G2ykVcaL02keaau02ZGCIMl6hsclZnU_gxQUAWNWV0VNBRC2asYgnCu66QiQliSEGC-RM4n_4Q9XX4c_ixu6wIe5hhjkF_b9clTtptp_pOpu6y-X5jdnWDPuEaEHpfEp3ljoCjXjLrH4gr7MvDKn-VtkkfW2X0Vw5QROijFF5VRqlSOWtTmkip9Old0IVsePbId22fqPreq4BeER730WC_cnFbPBGPRekQRdIedfMIVHNWvlbaUupP6LMmY65CkBpK4W2OpYJepcTNwlfFfExUkrzGQefUa2rh9eRomyaA9Uqrez8m-EA
                )

            [@metadata] => Array
                (
                    [statusCode] => 200
                    [effectiveUri] => https://cognito-idp.ap-northeast-1.amazonaws.com
                    [headers] => Array
                        (
                            [date] => Thu, 22 Sep 2022 01:38:47 GMT
                            [content-type] => application/x-amz-json-1.1
                            [content-length] => 4000
                            [connection] => keep-alive
                            [x-amzn-requestid] => 2e5293eb-92a7-4290-b7a4-cd353d16e589
                        )

                    [transferStats] => Array
                        (
                            [http] => Array
                                (
                                    [0] => Array
                                        (
                                        )

                                )

                        )

                )

        )

    [monitoringEvents:Aws\Result:private] => Array
        (
        )

)
```

## 官方參考資料
### CognitoIdentityProviderClient
API 文件：https://docs.aws.amazon.com/aws-sdk-php/v3/api/class-Aws.CognitoIdentityProvider.CognitoIdentityProviderClient.html

### CognitoIdentityClient
API 文件：https://docs.aws.amazon.com/aws-sdk-php/v3/api/class-Aws.CognitoIdentity.CognitoIdentityClient.html
