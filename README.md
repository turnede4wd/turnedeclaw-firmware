English version: [README_EN.md](https://github.com/turnede4wd/turnedeclaw-firmware/blob/main/README_EN.md)

# ESP-Claw 連接器功能介紹

本專案在 ESP-Claw 韌體內建連接器（Connector），可用自然語言指令直接操作外部雲端平台與程式碼倉庫。平台憑證存於裝置 NVS，不會出現在對話中；操作走平台原生 MQTT／HTTPS 協定，只有找不到對應連接器時才由 Lua 腳本送 HTTP 請求。

## 支援的連接器

- OneNET：查詢功能點與最新屬性、上傳屬性、查近 7 天歷史、發佈 OneJSON 遙測。
- Blynk：讀取所有虛擬腳位、MQTT 上傳 DataStream、查歷史數據、檢查在線、觸發事件。
- ThingSpeak：更新 channel 欄位與狀態、批量寫入多筆資料、讀取 feed 或單欄位最新值。
- GitHub：讀取檔案與目錄、建立或更新檔案、Issue 與留言、最新 Release、觸發 Actions。

## 使用方式

用自然語言下指令即可，例如「讀取一次 DHT11 的數據上傳到 OneNET」、「把 README.md 改成 hello world!」。連接器會以已儲存的憑證執行，並回報平台實際回應。
