# Lab3 Preview Report
## Topics
* Cross-compiler tool chains
* CMake

## Cross-compiler tool chains
* introduction

 一個程是從寫出來到能執行需要從一般我們所寫的語言(C,c++,python等等)轉換為assembly language，接著再由assembler轉換成machine code(CPU可直接執行的instruction)，然而現實生活中存在許多不同的CPU架構，例如X86(intel), ARM, MIPS...對應不同的CPU，compiler compile出來的東西也必須對應到執行時所使用的CPU才能讓程式順利執行。因此，cross compilation的概念是可以在目前的平台上compile出其他平台上可執行的code，例如本次實驗中會用到的:我們會在電腦上(X86 platform)compile出在板子上可執行的code(ARM platform)，對一些沒有OS的裝置(例如microcontroller)非常重要，透過cross-compiler tool chain我們可以更方便的完成這項任務。

* Related parts of our lab

 由於本實驗所使用的嵌入式板子的CPU為ARM的架構，並不能使用我們在前幾次lab用gcc所compile出來的檔案(適用於X86)，因此我們需要ARM的cross-compile tool chain(本身作業於X86架構但compile出作業於ARM架構的code)。

* Questions about the topic or our lab:

 1.雖然目前為只好像都是用intel CPU得筆電(X86架構)，可是我們在使用windows上的許多軟體時好像並不需要注意自己電腦的CPU屬於哪個架構，這樣如果筆電是使用別的CPU這些程式也會需要不同版本嗎?

* Reference:

 1.老師講義

 2.計算機結構課本(Computer Organization And Design. David A. Patterson,John L. Hennessy著)

 3.https://en.wikipedia.org/wiki/Cross_compiler

## CMake

* introduction

 CMake為open-source, cross-platform的建構系統，本身由C++寫成，Cmake的功能與Unix系列系統的make類似，然而cmake並不會直接建構出最終軟體，而是依照compiler與platform產生標準建構檔，由於支援許多不同平台因此對於跨平台的開發非常重要。

* Related parts of our lab

 此次實驗需要安裝opencv在板子上，因此需要cmake執行auto cross-compile，按照實驗步驟下載opencv、解壓縮並用指定的cmake檔案取代原本的之後就可以開始設定cross-compile，在$PRJROOT/opencv/opencv-2.4.11/下建立build資料夾再執行cmake -DCMAKE_INSTALL_PREFIX=$PRJROOT/rootfs/usr/local -DCMAKE_TOOLCHAIN_FILE=../platforms/linux/arm-gnueabi.toolchain.cmake -DENABLE_NEON=ON ../，執行成功後就可以開始進行後續的make、test階段。

* Questions about the topic or our lab:

 1.雖然大概有點理解了旦還是不太懂cmake與之前裝一些library時用的make真正差在哪

* Reference:

 1.老師講義
 
 2.https://cmake.org/
 
 3.https://en.wikipedia.org/wiki/CMake