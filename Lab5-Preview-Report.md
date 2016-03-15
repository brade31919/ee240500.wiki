### Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

### Accelerometers
* introduction

 加速計又稱加速針、加速度傳感器、重力加速度傳感器等等，為一種測量"proper acceleration(g-force)"的裝置，Proper acceleration和coordinate acceleration(rate of change of velocity)並不同，靜止狀態下加速計測量proper acceleration會測得 g= 9.81 m/s^2而自由落下時則會測得0。

 依據工作原理分電容式加速度計、壓電式加速度計、霍爾效應加速度計、MEMS技術加速度計等等。MEMS裝置，有時只由一個懸臂和一個重鎚組成，利用撓曲和電路來測量加速度。MEMS加速規可以測量幾千個G的幅度，單軸、二軸、三軸都可以，電容則是透過加速運動會改變兩塊平板間距離進而透過容值的改變換算出加速度。

 應用方面精密的加速計(內含 inertial navigation systems)可用在飛機或飛彈系統，而一般的加速計則可用在數位相機、平板等校正銀幕方向、汽車偵測安全氣囊的彈出時機以保護駕駛安全等各式工業應用。

* Related parts of our lab

 本次實驗中會用到KL25 micro-controller FRDM-KL25Z，此micro-controller上有3D accelerometer、touch sensor，我們將會利用3D accelerometer來獲取加速度資訊加以處理，3D accelerometer也是上方介紹accelerometer的其中一種，所用的是MMA8451Q-3-axis accelerometer，為一種capacitive accelerometer，low power是其特色之一。

* Questions about the topic or our lab

 目前沒有

* Reference

 1.http://cache.nxp.com/files/sensors/doc/data_sheet/MMA8451Q.pdf

 2.https://en.wikipedia.org/wiki/Accelerometer

 3.https://developer.mbed.org/handbook/mbed-FRDM-KL25Z

### Web framework like ruby on rails, django, etc
* introduction

 Web framework 或稱 web application framework (WAF) 為一種 software frameworkm 用來協助 web applications 例如 web services, web resources, web APIs等等的開發，使用web framework可以使許多開發網頁時常遇到的類似工作例如database access, templating frameworks, session management等等變得容易許多，提高共通性與可再用性。
 
 * **Ruby on Rails (ROR):**

   Ruby on Rails(官方簡稱為Rails)是使用Ruby這套開放原始碼(採用MIT授權)、物件導向程式語言所開發的Web開發框架，主要用於開發資料庫網站應用程式。Rails是一套專業的開發框架，採用了MVC(Model-View-Control)模式、內建支援單元測試和整合測試、支援Ajax和RESTful介面、ORM機制，以及支援各種最新的業界標準像是HTML5、JQuery等等功能。

    Rails的哲學包括以下指導原則：

    1.不要重複自己(DRY: Don’t Repeat Yourself)

    2.慣例勝於設定(Convention Over Configuration) – Rails會預設各種好的設定跟慣例，而不是要求你設定每一個細節到設定檔中。
  
    3.REST是網站應用程式的最佳模式 – 使用Resources和標準的HTTP verbs(動詞)來組織你的應用程式是最快的方式。

 * **Django:**

   Django 是 Python 最著名的 Web Framework，一些知名的網站如 Pinterest, Instagram, Disqus 等等都使用過它來開發。
它有以下的特色：1.免費開放原始碼、2.著重快速開發、高效能、3.遵從 DRY ( Don't Repeat Yourself ) 守則，致力於淺顯易懂和優雅的程式碼、4.使用類似 Model–view–controller (MVC) pattern 的架構

 * **MVC架構(Model–view–controller):**

   MVC模式的目的是實作一種動態的程式設計，使後續對程式的修改和擴充功能簡化，並且使程式某一部分的重複利用成為可能。軟體系統通過對自身基本部分分離的同時也賦予了各個基本部分應有的功能。專業人員可以通過自身的專長分組：

     Controller - 負責轉發請求，對請求進行處理。

     View - 介面設計人員進行圖形介面設計。

     Model - 程式設計師編寫程式應有的功能（實作演算法等等）、資料庫專家進行資料管理和資料庫設計(可以實作具體的功能)

* Related parts of our lab
 此次實驗中會將3-axis accelerometer所測得的資料透過網路與板子溝通時會用到相關知識

* Questions about the topic or our lab

 目前沒有

* Reference

 1.https://djangogirlstaipei.gitbooks.io/django-girls-taipei-tutorial/content/django/introduction.html

 2.https://ihower.tw/rails4/intro.html

 3.https://zh.wikipedia.org/wiki/MVC

 

 