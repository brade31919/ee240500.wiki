## Topics
 * Network file systems 

## Network file systems 
 * introduction

 Network file system最早由Sun公司所開發，主要功能是希望透過網際網路讓不同裝置、作業系統可以透過網路分享各別檔案，用戶(client)需擁有相對應的權限便可以存取伺服器(server)端export的檔案或目錄，最方便的是用戶(比方自己的電腦)可以將這個export的目錄掛載(mount)到自己的電腦目路中，就如同平常掛上隨身碟、外接硬碟一樣，這個被export的資料夾就會出現在檔案系統中，可以直接用cp、mv等指令操作，而不需使用其他複雜指令，十分方便。

 * Related parts of our lab

 此次實驗將會把host端當成NFS server而板子為client，安裝有NFS功能的kernel於板子上後便可將host端file system的某部分做為板子的root file system。

 * Questions about the topic or our lab

 雖然network file system可以當作local directory般使用但當網路出狀況實執行中的指令或程式要如何應對?

 * Reference
 
 1.https://en.wikipedia.org/wiki/Network_File_System

 2.http://linux.vbird.org/linux_server/0330nfs.php#ps1