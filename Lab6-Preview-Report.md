### Topics
* Root file system build tools (do not limited to Linux or Yocto)

### Root file system build tools
* introduction
 Root file system為一位在與root directory同一個partition下的file system，所有其他file system都是mount 在其下的一塊分支。根據不同的作業系統會有不同的root file system，root file system的主要內容有開機所需用到的檔案(/boot)、使系統進到使用者可正常使用、掛載其他file system的狀態以及修復毀損檔案等等所必須的各類檔案，以linux來說就是"/"以及"/"之下的/boot、/dev、/etc、/bin等等。
   