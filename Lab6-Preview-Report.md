### Topics
* Root file system build tools (do not limited to Linux or Yocto)

### Root file system build tools
* introduction

 Root file system為一位在與root directory同一個partition下的file system，所有其他file system都是mount 在其下的一塊分支。根據不同的作業系統會有不同的root file system，root file system的主要內容有開機所需用到的檔案(/boot)、使系統進到使用者可正常使用、掛載其他file system的狀態以及修復毀損檔案等等所必須的各類檔案，以linux來說就是"/"以及"/"之下的/boot、/dev、/etc、/bin等等。

 由於Embedded system上通常資源有限，或者並不需要用到像PC上如此完整的file system，因此root file system只需要包含基本能支援此device各項功能正常運作的最小集合就好。因此，隨著device不同，對檔案系統建置時的選擇也不同，一切都需從"/"開始自行選擇接下來整個system的架構、需要include的file等等，因此才出現build tools可以讓我們更方便建立自己所需的embedded root file system。

 以下簡介一些不同的build tool:

 * Buildroot:

   Buildroot為一套簡易、快速建置embedded linux的build tool，其所使用的kconfig屬於embedded linux開發者較熟悉的configuration interface。buildroot的make file也相較於其他tool而言較簡短易懂，由於只建置"需要"的部分，其build system的時間也因此相對快速(約15~30分鐘)，支持多種CPU的架構，包括x86、ARM、MIPS等。功能也相當多樣，可以生成cross-compile tools，filesystem，kernel image和bootloader等等，較適合small~medium size的embedded system。

 * OpenWRT:

   以Buildroot為基礎，OpenWRT提供一個可添加software package的fully writable filesystem。這使使用者可以自由的選擇應用程式和配置，而不必受裝置提供商的限制，並且可以使用一些適合某方面應用的軟體包來客製你的裝置。對於開發者來說，OpenWrt是一個框架，開發者不必麻煩的構建整個韌體就能得到想要的應用程式；對於使用者來說，這意味著完全客製的能力。常用在建置router的embedded system。

 * Yocto Project:

    為一Linux Foundation發起的自由軟體專案計劃，其目的為製作一套tools、processes以創造出可以提供嵌入式linux發行版的軟體工具，以改善軟體發展流程。Yocto Project的優點如下：具有高質量的構建係統，平等地支援所有主流的嵌入式架構(ARM、Power PC、MIPS、x86(32＆64位))，緊密跟蹤許多上游開源項目的最新發布版本，具有統一的Linux BSP格式和應用程序開發套件，還可輕鬆地實現從原型切換到商用嵌入式Linux產品。其core component有：Bitbike, Openembedded-core, Poky。

    Bitbike為一build engine，內容包含建置各種packages以及filesystem所需的download、configure、build程序。

    Openembedded-core為一改良自buildroot的系統，提供了所有building所必需的recipes、clasees和相關功能。

    Poky是Yocto Project的一個参考構建系統。它包含BitBake、OpenEmbedded-Core、BSP以及整合到構建過程中的其他任何程序包或layers，支援cross compilation為其重要特色之一，符合Yocto的核心理念。

* Related parts of our lab

 本次實驗將會藉由 Yocto 來協助我們建立一個由使用者自訂且適合在所使用板子Nitrogen6X上運作的 root file system。

* Questions about the topic or our lab
 
 在撰寫預報時查詢build tool機乎沒看到linux以外作業系統的build tool，想知道其中原因。

* Reference:

 1.http://www.linfo.org/root_filesystem.html

 2.http://elinux.org/images/9/9e/Buildroot2.pdf

 3.https://buildroot.org/

 4.http://www.autooo.net/utf8-classid105-id112415.html

 5.http://www1.ee.nthu.edu.tw/ee240500/notes/lab6/doc/yocto-slides.pdf

 
   