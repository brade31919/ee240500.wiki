# Lab2 Preview Report
### Topics
* Booting process of an embedded system board
* OS kernel and file system

### Booting process of an embedded system board
* introduction:

在硬體(個人桌電、筆電)開機或reset後，首先執行的是BIOS程序，設定一些CPU 與周邊設備的溝通時脈、開機裝置的搜尋順序、硬碟的大小與類型以及與 CPU 溝通的 IRQ 岔斷等等的資訊，以及進行開機自我測試 (Power-on Self Test, POST)。

接著BIOS便會將磁碟中的Boot Loader 讀到系統的 RAM 中，然後將控制權交給 OS Boot Loader，Boot Loader 程式安裝於開機裝置的第一個磁區 (sector) 內，也就是MBR (Master Boot Record, 主要開機記錄區)。Boot Loader 的最主要功能是要認識作業系統的檔案格式並據以載入核心到主記憶體中去執行。 由於不同作業系統的檔案格式不一致，因此每種作業系統都有自己的 boot loader！

而在嵌入式系統中，通常並沒有像 BIOS 那樣的固件程序（注，有的嵌入式 CPU 也會內嵌一段短小的啟動程序），因此整個系統的加載啟動任務就完全由 Boot Loader 來完成。通過這段程序，我們可以初始化硬件設備、建立內存空間的映射圖，從而將系統的軟硬件環境帶到一個合適的狀態，以便為最終調用操作系統內核準備好正確的環境。通常，Boot Loader 是嚴重地依賴於硬件而實現的，特別是在嵌入式世界，不同的CPU架構有不同的Boot Loader
* Related parts of our lab:
* Questions about the topic or our lab