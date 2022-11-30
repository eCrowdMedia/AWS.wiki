# AWS API Gateway (apis)

## 建立 api gateway
* 官方參考教學：[教學課程：建置具有非 HTTP 代理整合的 REST API](https://docs.aws.amazon.com/zh_tw/apigateway/latest/developerguide/api-gateway-create-api-step-by-step.html)

### 階段名稱 (stages)
`階段名稱(Stage name)` 與 `resource` 路由名稱不影響，為區隔版本，還是建議加上 `dev`、`test`、`production` 的字樣

### 資源名稱 (resources)
當有使用自訂網址時，會做`api mappings`操作，`stage name` 會被隱藏到自訂網址裡，所以 `resources` 就必須與 `swagger ui` 定義的名稱一致，在打 api 時的路由才會相同

例：

原始網址：`https://l4emyu384k.execute-api.ap-northeast-1.amazonaws.com/moopub-test/moopub/v1/notification`

自訂網址：`api-gateway.readmoo.tw.joyce.ohread.com`

API MAPPINGS 後變成
`api-gateway.readmoo.tw.joyce.ohread.com/moopub/v1/notification`

### 建立 url path 參數
* 先找到你要增加的路徑，在 `actions` 的下拉按鈕中，一樣選擇 `create resource`，在設定畫面上
	* `Resource Name` (必填)填上參數名稱
	* `Resource Path` (必填)填上參數名稱，必需再包上 `{}`。例： `{user_id}`
	* `Enable API Gateway CORS` 不勾選沒關係，後續仍可設定，最後按下 `create resource`

### 建立各種請求參數(Request parameters)
* 無論是何種參數定義，都必須先在 `Method Request` 頁面裡先建立完畢，再到 `Integration Request` 補上 `Mapped from` 的內容

### Method Request
* Request Paths (網址參數)
* URL Query String (?q=1&a=2)
* HTTP Request Headers (http header)
* Request Body (json code)

### Integration Request
* URL Paths Parameters：`method.request.path.<path name>`
* URL Query String Parameters：`method.request.querystring.<query string name>`
* HTTP Headers：`method.request.header.<header name>`
* Request Body：使用定義好的 model，未實測。 method 為 GET 則沒有此項目

### 建立各種回應(Response)
* 與 request 相同，也是必須在 `Method Response` 先建立好預定的 `http status`，再到 `Integration Response` 操作 `Add integration response`

### 端點 api 的 http status
其中 `HTTP status regex` 這裡是抓取<font color="#f00">端點 api 定義的 `http status`</font>，端點 api 有判斷到錯誤，務必要定義到 `http_response_code` 傳出

### [http status 200]
前端在打 api gateway，要帶上 `cookie` 參數時，會加上 `withCredentials = true` 這個參數，通過瀏覽器會做檢查，以下必須注意
<font color="#f00">
* Access-Control-Allow-Origin (不可帶 `*`，要帶完整的網址，https://*.readmoo.tw 也不行)	
* Access-Control-Allow-Credentials (必須帶 `'true'`)
</font>

↓ 此圖設定位置在 **Method Response** 頁面
![](https://i.imgur.com/T6Ch2kH.png)

↓ 此圖設定位置在 **Integration Response** 頁面
![](https://i.imgur.com/dlWD5q3.png)


### [http status 400]
![](https://i.imgur.com/TPfvyCS.png)


#### Mapping Templates
定義端點 api 回傳的樣式，基本使用 `application/json`
由於 swagger 在回傳都會帶 data 這名稱，因此在加上這樣語法
```json=
{"data":$input.json('$')}
```
官方參考文件：[API Gateway 映射範本和存取記錄變數參考](https://docs.aws.amazon.com/zh_tw/apigateway/latest/developerguide/api-gateway-mapping-template-reference.html#input-examples-mapping-templates)

## 測試 api gateway
![](https://i.imgur.com/RRVwfV2.png)

透過上面的官方教學，已經可以使用 `url path`、`url query string`做參數的傳遞，<font color="#f00">在測試正確後，務必操作 `deploy api` 的動作，才能將測試的設定值做儲存</font>

## 部署 api gateway
完成部署後，將會在 `stages` 裡看見剛剛部署後的名稱，這裡可以做各項設定



## 增加 api 版本
* 到 `stages` 頁面中，選擇要使用的 stage，並在頁面中找到 `export` 頁籤，找到 `export as swagger` 滑過去後，點選 `yaml` 就會自動下載
* 開啟下載好的 `yaml`，修改其中的內容，再回到 `Resources` 頁面，點 `actions` 下拉選單裡的 `import api`，即可選擇修改好的 `yaml` 檔匯入
* 匯入、測試完成，再做 `depoly api` 即可


## 打往readmoo端點 api 重點
### WAF
由 api gateway 通過到平台 api 時，需要透過 aws 上的  WAF  增加規則，才能順利通過，其 api gateway 傳遞 $_SERVER  的內容主要有幾種
* HTTP_USER_AGENT (例：AmazonAPIGateway_l4emyu384k)
* HTTP_X_AMZN_APIGATEWAY_API_ID (例：l4emyu384k)
* HTTP_X_AMZN_TRACE_ID (會變動)
### readmoo 平台
路徑：`applications/store/controllers/cases/Aws.php`
在 __construct()  裡

```=
in_office() or show_error('Invalid access', 403);
```
↑要遮掉才能通過到 readmoo  的 api 


```=
if (!in_office() && strpos(
    $this->input->server('HTTP_USER_AGENT'),
    'AmazonAPIGateway'
) !== 0) {
    show_error('Invalid access', 403);
}
```
↑已在測試機修改

### 自訂網域
使用網址：`api-gateway.readmoo.tw`
路由對應：`api-gateway.readmoo.tw.<開發人員帳號>.ohread.com`
開發人員帳號：
* joyce
* steve
* daniel
* dylan
* willy
* liangyu

### 端點API文件
api gateway 可以匯出 swagger 的 json 、yaml
文件：https://readmoo.tw/api/doc/index/moopub/v1

# AWS API Gateway (Custom Domain Names)
* 在此建立新網域時，要先到 `AWS Certificate Manager` 請求一個公開的 `certificate`，輸入 aws readmoo 環境中既有的網址，然後提交請求
* 此動作需要由 willy 協助處理，這個請求要到 `route53` 建立 domain，再將 `cname` 定義到 dns
* 通過後，回到 `Custom domain names` 找到 `api mappings`，將已經設置好的 api 在此做設定


![](https://i.imgur.com/2Vm8mAs.png)

![](https://i.imgur.com/1Ly0ugk.png)

![](https://i.imgur.com/qbxPVh5.png)


## API mappings之後
必須將 `API Gateway domain name` 在帶回到`Route53` 更新我們的託管區域

**目前有更新的**
* daniel
* joyce

**未更新的**
* dylan
* steve
* willy
* liangyu

![](https://i.imgur.com/rmOr9fO.jpg)
↑這是由 willy 協助處理

設定完畢後，就可以透過新的網址執行，也可以重新 deploy api 再進行測試