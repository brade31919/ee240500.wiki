# Lab2 Preview Report
### Topics
* Booting process of an embedded system board
* OS kernel and file system

### Booting process of an embedded system board
* introduction:

 在硬體(個人桌電、筆電)開機或reset後，首先執行的是BIOS程序，設定一些CPU 與周邊設備的溝通時脈、開機裝置的搜尋順序、硬碟的大小與類型以及與 CPU 溝通的 IRQ 岔斷等等的資訊，以及進行開機自我測試 (Power-on Self Test, POST)。

 接著BIOS便會將磁碟中的Boot Loader 讀到系統的 RAM 中，然後將控制權交給 OS Boot Loader，Boot Loader 程式安裝於開機裝置的第一個磁區 (sector) 內，也就是MBR (Master Boot Record, 主要開機記錄區)。Boot Loader 的最主要功能是要認識作業系統的檔案格式並據以載入核心到主記憶體中去執行。 由於不同作業系統的檔案格式不一致，因此每種作業系統都有自己的 boot loader！

 而在嵌入式系統中，通常並沒有像 BIOS 那樣的固件程序（注，有的嵌入式 CPU 也會內嵌一段短小的啟動程序），因此整個系統的加載啟動任務就完全由 Boot Loader 來完成。通過這段程序，我們可以初始化硬件設備、建立內存空間的映射圖，從而將系統的軟硬件環境帶到一個合適的狀態，以便為最終調用操作系統內核準備好正確的環境。通常，Boot Loader 是嚴重地依賴於硬件而實現的，特別是在嵌入式世界，不同的CPU架構有不同的Boot Loader。
* Related parts of our lab:

 由於這次實驗所使用的嵌入式系統為Nitrogen6X，U-boot為一open source, universal boot loader，因此選為啟動板子的boot loader，將其安裝至Nitrogen6X的flash中，這樣才可以以此板子為往後開發環境並接續接下來的TFTP(Trivial File Transfer Protocol)傳輸接下來要用的檔案至板子。

* Questions about the topic or our lab:

 1.在lab步驟中不是很了解為何要將boot loader裝至SD卡再用它在板子安裝新的U-boot
 2.為何安裝Ubuntu後還是得進入BIOS才能選擇啟動Ubuntu?(為何default是啟動Windows?)

* Reference:

 1.老師網路上講義

 2.http://blog.xuite.net/tzeng015/twblog/113272952-%E5%B5%8C%E5%85%A5%E5%BC%8F%E7%B3%BB%E7%B5%B1+Boot+Loader+%E6%8A%80%E8%A1%93%E5%85%A7%E5%B9%95

 3.Wikipedia

 4.http://www.stlinux.com/u-boot/introduction

###OS kernel and file system
* introduction:
 OS kernal為作業系統的"核心"，平時在使用電腦時計算需要CPU、有些程式或遊戲會用到繪圖卡GPU、音樂需要音效卡，這些都是硬體，OS kernal即為這些硬體的管理者，Windows有Windows的OS kernal，Linux也有自己的kernal。OS kernal通常是系統上的一個檔案，開機時先經BIOS接著booting process後便會將kernal載入記憶體中，kernal便會驅動主機各項硬體的偵測程式與驅動模組，管理各項I/O，分配各程式可始用的硬體資源、時間等等擁有最高的管理權限，雖然執行任務的是硬體但是若缺少OS kernal使用者將無法有效管理、協調複雜的硬體資源。

 檔案系統是一種儲存和組織電腦資料的方法，檔案系統使用檔案和樹形目錄的抽象邏輯概念代替了硬碟和光碟等物理裝置使用資料塊的概念，使用者使用檔案系統來儲存資料不必關心資料實際儲存在硬碟（或者光碟）的位址為多少的資料塊上，只需要記住這個檔案的所屬目錄和檔案名。在寫入新資料之前，使用者不必關心硬碟上的那個塊位址沒有被使用，硬碟上的儲存空間管理（分配和釋放）功能由檔案系統自動完成，使用者只需要記住資料被寫入到了哪個檔案中。不同的作業系統有不同的file system，完成硬碟分割後的"格式化"就是為了讓這些空間能成為作業系統能夠利用的『檔案系統格式(filesystem)』，Linux 的正統檔案系統則為 Ext2(Linux second extended file system, ext2fs)。
 

* Related parts of our lab:

 了解檔案系統與一個作業系統的OS kernal可以讓我們更全面的了解這個作業系統的運作模式，以及硬體與軟體的溝通、協調，當然也可以更了解在lab中所作的各種指令被後意義。

* Questions about the topic or our lab:

1.自己電腦的GPU或其他硬件有時會更新"驅動軟體"，這些驅動軟體在系統中的地位為何？OS kernal如何與這些驅動軟體interact?

* Reference:

 1.http://linux.vbird.org/linux_basic/0540kernel.php#intro_whatiskernel
 2.http://linux.vbird.org/linux_basic/0230filesystem.php#harddisk-inode
