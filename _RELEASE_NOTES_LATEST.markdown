> ☕️ **唯音輸入法專案目前[正在接收贊助](https://vchewing.github.io/SPONSOR_ME.html)**，將用於年度維護更新、Apple 開發者年費等開銷。
>
> 請務必閱讀《[新手上路](https://vchewing.github.io/onboarding/)》與《[FAQ](https://vchewing.github.io/faq/)》，這便於您將唯音輸入法迅速配置成您想要的樣子。您也可以將這些鏈接丟給各種互動式 AI 服務來幫您解讀。

#### 5.1.4 版針對 5.1.3 版更新了下述內容：

- 懶人包總結：大幅削減了偏好設定視窗的記憶體佔用；針對 macOS 10.9 開始偏好設定視窗重寫了大部分的被用到的 AppKit 元件、繞開了 macOS 26 系統下的 AttributeGraph 開銷。
- 體驗：[所有發行版] SwiftUI 版偏好設定（macOS 14.x、15.x 與 27 以上）改為只建構當下的分頁——此前開窗會一次把十二頁全部建好（含語彙編輯器與三張表格頁）；並把語彙編輯器的內容狀態上移到與視窗同壽的模型，切換分頁不再遺失尚未存檔的文字。量測：開窗之 `malloc inUse` 自 110.0–112.4 MB 降至 43.9–44.1 MB（macOS 27、Apple M4 實測）。
- 體驗：[所有發行版] AppKit 版偏好設定（macOS 10.9–13.x 與 26 的預設介面，其餘系統可按住 Option 選「偏好設定」叫出）改用本專案自繪的控制項（`AppKitCrafted`）：macOS 26 起，原生的開關、下拉選單、按鈕、文字欄與區塊方框一進視窗就會被系統摻入 AttributeGraph 開銷（每顆開關約 34.5 KB、每個下拉選單約 89 KB 起跳），自繪者則為零。量測：開窗之行程 footprint 自 161.2 MB 降至 89.8 MB、AttributeGraph 自 11.6 MB 降至 2.0 MB（macOS 27、Apple M4 實測）。10.9–15.x 本來就沒有這筆開銷，該處只是換了畫法。
- 修復：[Aqua 紀念版] 針對 macOS 10.9 額外修補了與偏好設定畫面有關的一些美術瑕疵。
- 行為：[所有發行版] AppKit 版設定介面的側欄分頁圖示改用同捆點陣圖：macOS 10.9–13.x 與 14.x 以上自此畫同一套圖示（此前 14.x 以上改走 SF Symbols）。AppKit 版的控制項既已改為自繪，其外觀與系統原生控制項會有細微差異——macOS 10.9 的按鈕尤其如此（沿用 Aqua 風格之立體感）。
- 辭典：[所有發行版] 例行語彙資料更新＆複元圖資料更新。

#### 關於 Apple Developer 公證 & 安裝包 SHA256：

- 本次提供的安裝檔案均已做公證處理。
- 如果遇到 pkg 安裝包故障的話，請嘗試以「-alternative.zip」結尾的安裝程式。
- 從唯音輸入法 5.1.3 版開始，App 簽證全面改採 G2 Sub-CA 簽證（包括新的 PKG 安裝包亦改採此簽證方式）。此前發行的舊版的 PKG 格式的安裝包自 2027 年 2 月 1 日起會全部無法使用。

[macOS 12+] vChewing-macOS-5.1.4-signed-alternative.zip (個人用戶推薦使用該安裝包)
1daee332949ec402a216e750af125ff3a7767266a9f16b217b28a1a6c6e11a2f

[macOS 12+] vChewing-macOS-5.1.4-signed.pkg (僅建議 Homebrew 或企業電腦藉由終端機批次部署時使用，部署時請勿使用管理員權限)
48226a0694f74de86ac76a50aae647d7f4d8b9e847dc62f09b8990266b7188cb

[macOS 10.09 ~ 12.x 專用] vChewingAqua-5.1.4-signed.zip
50be58bb20933921b77d9cc96abbe9c6d5b9200c100fd0be8993f196e7fe4717
