# File Storage

## 取得一張圖片的結論
- 使用相機拍一張照
    - 提供 Uri with content scheme: 系統會將照片存在我們提供的Uri, onActivityResult 不會回傳任何data, 請自行前往提供的Uri存取照片
- 從相簿選取照片
    - 無須提供Uri, 直接給你該圖片的 Uri, 雖然這裡系統提供的是 content scheme, 但這個可以取得絕對路徑
- 使用系統工具剪取圖片
    - 須提供圖片來源的 Uri, 從相機來的就用指定 Uri 取得圖片, 從相簿來的就使用系統提供的圖片 Uri
    - 須指定剪取完成後儲存圖片的 Uri, 這裡要提供絕對路徑 file scheme

## 存取絕對路徑
現在存取絕對路徑會失敗, 這篇[stackOverFlow](https://stackoverflow.com/questions/42508383/illegalargumentexception-column-data-does-not-exist)
告訴你官方不建議大家去找出絕對路徑了, 可以參考這篇部落格[文章](https://inthecheesefactory.com/blog/how-to-share-access-to-file-with-fileprovider-on-android-nougat/en),
同時他也附上官方的[Blog文章](https://android-developers.googleblog.com/2016/12/introducing-the-exifinterface-support-library.html)
, 裡面寫得很詳細, 裡面還特地點出大家最需要Exif的就是圖片的旋轉角度, 官方告訴大家現在有ExifInterface Support Library可以直接將Uri轉為ExifInterface, 不需要先取得絕對路徑再轉為ExifInterface了


## 從相機取得圖片 (比較模擬器與實機的差異)

### 自訂Uri給相機
自訂Uri的情況下, 模擬器與實機都必須從自訂Uri取得圖片

| 自訂Uri的回傳資料 | 模擬器 | 實機 |
|:-----|:-----:|:-----:|
| Intent data |  Not Null | Null |
| (Uri)data.getData() |  Null | Null  |
| Bundle.getExtra() | Null |  Null |

### 不提供Uri給相機
不提供Uri給相機的情況下, 模擬器要與實機使用共同的程式碼必須從Bundle.getExtra()直接取得Bitmap的Data
, 但缺點是這個Bitmap是原始的Bitmap, 問題在於檔案有可能過大。

| 不提供Uri的回傳資料 | 模擬器 | 實機 |
|:-----|:-----:|:-----:|
| Intent data |  Not Null | Not Null |
| (Uri)data.getData() |  Null | Not Null  |
| Bundle.getExtra() | Not Null |  Not Null |

結論: 還是使用自訂Uri提供給相機回傳到指定位址吧。

## 從相簿取得圖片
從相簿取得圖片的方式一律不用提供Uri, 因為相簿不會額外幫你存一張到你指定的Uri, 他會自帶一個Uri回來給你, 直接使用相簿提供的Uri進行圖片處理。

## 裁剪圖片

- 提供 Uri with content scheme, 無法使用系統剪裁工具
- 提供 Uri with file scheme, 正常運作