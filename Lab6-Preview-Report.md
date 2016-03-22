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

   


* Reference:
 1.http://www.linfo.org/root_filesystem.html

 2.http://elinux.org/images/9/9e/Buildroot2.pdf

 3.https://buildroot.org/

 4.

 
   