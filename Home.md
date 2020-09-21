
## 專案結構

```
├── src
│   ├── app
│   │   ├── help.js
│   │   ├── index.js
│   │   ├── middlewares
│   │   │   ├── error-handler-middleware.js
│   │   │   ├── help.js
│   │   │   └── require-valid-city-middleware.js
│   │   ├── routes
│   │   │   ├── index.js
│   │   │   └── weather.js
│   │   └── server.js
│   ├── cron
│   │   ├── index.js
│   │   ├── tasks
│   │   │   ├── fetch-weater-task.js
│   │   │   └── index.js
│   │   └── thread-init.js
│   ├── errors
│   │   ├── empty-resource-error.js
│   │   ├── unauthorized-error.js
│   │   └── unknown-error.js
│   └── models
│       ├── db-connect.js
│       └── weather-model.js
└── tests
    └── spec
        ├── app
        │   └── weather.test.js
        ├── cron
        │   └── fetch-weather-task.test.js
        ├── datas
        │   └── weather-opendata.json
        └── helps
            └── clear-all.js
```

本專案資料夾結構如上，每個部份的責任如下 : 

* app : restful api service 的實際運作碼。
* cron : cron service 的實際運作碼。其中這裡每一個 task 都會開啟一個 thread 來進行處理。
* models : 進行實際資料操作的地方。cron 與 app 皆使用。
* errors : 錯誤處理定義。
* tests : 測試相關程式碼。

## 資料庫的選擇

本專案選擇使用 mongodb 來進行開發，主要基於以下幾個理由與假設 : 

* 沒有使用到太多 join 的操作。
* 幾乎沒有更新資料的操作。
* 沒有什麼需要使用事務操作並包證 ACID 的操作。
* 假設此服務未來只往單純的抓 opendata 資料，並且在讀取。則未來擴展比較方便，因為 client 變動較小 ( 如果是 mysql 要擴展大表的下一步，那就是分庫、分表方案，但這時麻煩就是在於 client 端，如果在最開始設計時，沒有一個資料庫中間層，那幾乎是要大改)。

不過說實話，在實務上要選擇那個資料庫，我覺得有個很大的前提 : 

> 看公司的資料庫生態系。

因為很多情境下，在成本考量，可能有多個服務在一起使用一個資料庫，而且你的使用量也不大的情況，那這時我相信正常來說 DBA 不會給你開新的資料庫，
並經維護成本變大，且成本也增加。

不過說實話，這個 homework 會選用 mongodb，只是為了回憶一下 mongodb 的相關知識。

## 排程的設計

此專案排程是使用 nodejs multi thread 來進行設計，每一個 task 都會開啟一個 thread 來處理，這有以下幾個好處 : 

* 避免在進行 cpu 運算與 file i/o 時，single process 的 cron 會被干擾問題。假設我們是使用一個 process 來跑多個 task，假設有個 task 需花費大量的 cpu 來運算，或是需要開啟多個 file i/o 的情況下，其它 task 就算時間到了也不會運行，因為資源都被占據了。
* 避免一個 task 任務崩潰，導致整個排程死掉。

基本概念是這樣，不過本專案因為時間有限，所以這個機制事實上還有幾個地方沒處理 : 

* task thread 死掉重啟機制。
* 各 thread 的錯誤 log 處理。

## API的設計

本專案提供很簡單的 api 來提供用戶查詢天氣。

```
curl 127.0.0.1:3000/weathers/01

{ 
  "city":"台北市",
  "maximum_temperature":29,
  "minimum_temperature":23
}
```

雖然可以用到事實上有幾個事情沒處理 : 

* 查詢的彈性，通常這種天氣用 api 會設計成 search 來使用。不過時間有限，就先提供此種 api。
* 權限驗證。以現實情況下，正常是會接 auth 來處理。不過時間有限，就先沒處理它。

