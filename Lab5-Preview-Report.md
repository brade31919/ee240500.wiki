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
