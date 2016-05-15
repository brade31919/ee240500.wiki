## 探測機

### Objective:

 讓Boe-Bot Robot可以自動將封閉環境(Ex:教室、一般居家單層樓等等)的所有角落都走過一遍，紀錄走過的路徑並且利用路徑上所記錄的圖片資訊給予使用者2D或者更好能做到3D的資訊。

 如果時間允許，還可以作手動遙控部分並且讓車子可以在自走狀態與手動狀態切換。

### List of software or hardware components:

* Software:
 * javascript: 於host端透過接收的資訊加以整理、呈現於網頁上。
 * lighttpd: Nitrogen6x端建立http server傳輸資訊。
 * C/python code: 處理接收到的資料。
 * OpenCV library: 協助處理影像。
 * propeller C: 撰寫控制車子的演算法

* Hardware:
 * Boe-Bot Robot: 理想上車子要負責帶著web cam繞行環境並透過sensor蒐集資訊決定路徑。
 * Webcam: 捕捉行車路徑上影像。
 * 車上各式sensor: 提供行車需要資訊。
 * Nitrogen6X: 負責接收車子回傳之資料做處理，完成傳回host端，如果板子效能不足則傳回host端處理。
 * Host: 接收板子送回的資訊並繪製於網頁上

### Schematic or flow diagram of your system
 * Final: 車子將web cam拍攝到的frame、sensor的移動、距離資料傳給板子 => 板子決定車子該怎麼移動並整理已經走過的路徑、距離感測器的資料、圖片資料 => 整理結果傳至網路上 => Host端接收並畫出路徑與室內圖。