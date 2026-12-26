> ☕️ **唯音輸入法專案目前[正在接收贊助](https://vchewing.github.io/SPONSOR_ME.html)**，將用於年度維護更新、Apple 開發者年費等開銷。
>
> 請務必閱讀《[新手上路](https://vchewing.github.io/onboarding/)》與《[FAQ](https://vchewing.github.io/faq/)》，這便於您將唯音輸入法迅速配置成您想要的樣子。您也可以將這些鏈接丟給各種互動式 AI 服務來幫您解讀。

#### 5.2.4 版針對 5.2.3 版更新了下述內容：

- 懶人包總結：修復了 PKG 格式的安裝包安裝完畢後無法使用 DOTF 功能的故障；移除了某個用不到的沙箱權能。
- 修復：[所有發行版] 修復了 PKG 格式的安裝包安裝完畢後無法使用 DOTF 功能的故障。該故障與簽章方法失誤有關、導致重排引擎無法正常啟動。
- 修復：[主流發行版] 從 App-Bundle 格式的安裝包所安裝的唯音輸入法移除了一項對正式簽章版本的輸入法而言不需要的沙箱權能。
- 辭典：[所有發行版] 例行語彙資料更新＆複元圖資料更新。

#### 關於 Apple Developer 公證 & 安裝包 SHA256：

- 本次提供的安裝檔案均已做公證處理。
- 如果遇到 pkg 安裝包故障的話，請嘗試以「-alternative.zip」結尾的安裝程式。
- 從唯音輸入法 5.1.3 版開始，App 簽證全面改採 G2 Sub-CA 簽證（包括新的 PKG 安裝包亦改採此簽證方式）。此前發行的舊版的 PKG 格式的安裝包自 2027 年 2 月 1 日起會全部無法使用。

[macOS 12+] vChewing-macOS-5.2.4-signed-alternative.zip (個人用戶推薦使用該安裝包)
4b32351d553be95253962347b273a6982d5d49ded22aee03fee36c942d39b1af

[macOS 12+] vChewing-macOS-5.2.4-signed.pkg (僅建議 Homebrew 或企業電腦藉由終端機批次部署時使用，部署時請勿使用管理員權限)
d1adf3a53f5ff2d4bf14b47446000116c3c63a56eacec940c7b202d8ad6df463

[macOS 10.09 ~ 12.x 專用] vChewingAqua-5.2.4-signed.zip
d71559f956fceb9e17373b80721e335919d5b824498d71a8b8780e17faf851c0
