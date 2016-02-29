# Lab3 Preview Report
## Topics
* Cross-compiler tool chains
* CMake

## Cross-compiler tool chains
* introduction

 一個程是從寫出來到能執行需要從一般我們所寫的語言(C,c++,python等等)轉換為assembly language，接著再由assembler轉換成machine code(CPU可直接執行的instruction)，然而現實生活中存在許多不同的CPU架構，例如X86(intel), ARM, MIPS...對應不同的CPU，compiler compile出來的東西也必須對應到執行時所使用的CPU才能讓程式順利執行。因此，cross compiler的概念是可以在目前的平台上compile出其他平台上可執行的code，例如本次實驗中會用到的:我們會在電腦上(X86 platform)compile出在板子上可執行的code(ARM platform)，對一些沒有OS的裝置(例如microcontroller)非常重要。