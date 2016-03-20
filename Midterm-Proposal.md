## 自走室內探測機

### Objective:
 讓Boe-Bot Robot可以自動將封閉環境(Ex:教室、一般居家單層樓等等)的所有角落都走過一遍，紀錄走過的路徑並且利用路徑上所記錄的圖片資訊重建該地點環境的空間資訊。
 
 期中有兩種方法，一種是利用三軸加速器做為遙控器，於網頁上繪製出車子的行經路徑，第二種是透過三軸加速模擬車子本身，由加速度資料回推車子行經路徑。

### List of software or hardware components:
* Software:
 * javascript: 於host端透過接收的資訊加以整理、呈現於網頁上。
 * lighttpd: Nitrogen6x端建立http server傳輸資訊。
 * C/python code: 處理接收到的資料、控制車子行動的演算法等等。

* Hardware:
 * Boe-Bot Robot: 理想上車子要負責帶著web cam繞行環境並透過sensor蒐集資訊決定路徑。
 * Nitrogen6X: 負責接收車子回傳之資料做處理，完成傳回host端，如果板子效能不足則傳回host端處理。
 * Host: 接收板子送回的資訊並繪製於網頁上

### Schematic or flow diagram of your system
 * Midterm: 三軸加速器的資料透過板子處理 => 整理成車子對應遙控所走的路徑 => 傳至網路 => Host端根據資訊繪製路徑圖
 * Final: 車子將web cam拍攝到的frame、sensor的移動、距離資料傳給板子 => 板子決定車子該怎麼移動並整理已經走過的路徑、圖片資料 => 整理結果傳至網路上 => Host端接收並畫出路徑與室內圖。