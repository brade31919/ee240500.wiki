# **室內探測機**

 利用NitrogenX、Boe-Bot與WebCam希望可以做出會在室內自己規劃路徑、避開障礙物並且可以透過sensor的資訊重見探測過的場景、障礙物的位置等等，Webcam則是希望可以與Boe-Bot結合，在路徑上每隔一段距離拍一張照片，透過SFM(stucture from motion)的方法重建室內的3D空間資訊。

## **Basic Concept**

 後來得知WebCam無法架到車上，因此分為兩個part進行：
 1. 利用Boe-Bot作為探測器本體搭載超聲波測距儀以及XBee，超聲波會量測前方、右方、左方的距離進行路徑判斷，並將選擇結果透過XBee傳回Nitrogen6X在板子上即時畫出目前走過的路徑情況(幾乎real time)。

 2. 利用Webcam每隔一秒擷取一張frame，並存成圖片檔在Nitrogen6X上，完成動作後再將板子上所存的圖片傳回Host端由Host端利用OpenSFM進行3D reconstuction，並將重建結果呈現於網路上。不使用板子執行這步是因為運算效能不足且許多library裝不上去，因此板子在此只作為蒐集資料的角色。

## **Hardware Requirement**

 1. Boe-Bot 

 ![](https://github.com/brade31919/ee240500/blob/master/725-32900a-L.jpg)
 2. Nitrogen6X
 3. XBee
 4. Webcam

## **Software Requirement**

 1. Opencv on Nitrogen6X
 2. Propeller C on Boe-Bot
 3. Python
 4. OpenSFM (https://github.com/mapillary/OpenSfM)
 5. Qt for compiling code to run on Nitrogen6X

## **How To Implement**

 * **Boe-Bot室內探測部分:**

  1. 利用超聲波測距儀測量前方、左方、右方的距離，並以自己車身長為單位(約20cm)若距離大於20cm代表可以前進

    ```
    servo_angle(PIN_SERVO_MID, 100);                
    pause(ping_pause*2.5);                                  
    dist0 = ping_cm(17);
       
    servo_angle(PIN_SERVO_MID, 1000);
    pause(ping_pause);
    dist90 = ping_cm(17);
    
    servo_angle(PIN_SERVO_MID, 1900);
    pause(ping_pause);
    dist180 = ping_cm(17);
    ```
         
  2. 根據所測得的距離決定是否可以移動，移動規則在我的設計下是第一圈會靠右側牆壁走，接著則是靠著之前走過的路徑走(一樣是靠右側)，逐漸往內圈縮小，最後可以把所有可以走的地方都走一遍，而對於不能走的部分則會記下其為障礙物，move為決定下一步要怎走，s為直走、r為右轉、l為左轉、o為迴轉：

    ```
    char Drive(int right, int front, int left)
{
  const int limit =20;
  char move;
  if(right<limit)
  {
    if(front>limit)
    {
      Straight();
      move = 's';
    }      
    else if(front<limit && left< limit)
    {
      Turn_over();
      move = 'o';
    }      
    else if(left>limit && front<limit)
    {
      Turn_left();
      move = 'l';
    }
  }   
  else
  {
    Turn_right();
    move = 'r';
  }   
}
```
  3. 決定好下一步該怎麼走後則準備透過XBee將資訊傳回板子，並在板子上畫出目前車子四周狀況，每次執行一次判斷並進行一次動作就會回傳5個signal分別代表目前satate(面朝上、下、左或右)、move(根據周圍情況所決定的動作:前進、左轉...)、左方是否有障礙、前方是否有障礙與右方是否有障礙：

     ```
    fdserial_txChar(xbee,package[0]);
    fdserial_txFlush(xbee);
    fdserial_txChar(xbee,package[1]);
    fdserial_txFlush(xbee);
    fdserial_txChar(xbee, lbm[0]);
    fdserial_txFlush(xbee);
    fdserial_txChar(xbee,fbm[0]);
    fdserial_txFlush(xbee);
    fdserial_txChar(xbee,rbm[0]);
    fdserial_txFlush(xbee);
```
  4. 板子端透過XBee將收到的資訊整理成即時狀況透過terminal顯示出來(source code為XBee.c)，原本如果板子可以執行python的繪圖library的話打算將matrix畫成立體呈現，但後來因為板子無法執行python繪圖library因此demo時沒做這部分(source code為plotmap.py):

     繪製出地圖:

   ![](https://github.com/brade31919/ee240500/blob/master/figure_1.png)

  5. 車子在室內走到無路可走後自己會停下來，完成探測。

 * **Webcam 3D reconstruction部分**

  1. 利用lab12中2.2的part所使用的code，透過Qt的opencv project將webcam所擷取的video frame存成jpg檔存在Nitrogen6X的儲存空間中，這邊因為整個Qt project相當龐大因此只簡單貼出將frame存出來的部分，整個project的code會附在code的部分：

    ```
    QImage ImageCapture::imageConvert(cv::Mat &matImage) {

    // Convert incoming openCV frame to Qt's image format in order to display.
    QImage qImage(
        (uchar*)matImage.data,
        matImage.cols,
        matImage.rows,
        matImage.step,
        QImage::Format_RGB888
        );
    clock_t t;
    t=clock();
    char buf[40];
    sprintf(buf,"image_%d.JPG",(int)t);
    //string out=string(buf);

    qImage.save(buf,"JPEG");


    return qImage.rgbSwapped().mirrored(true, false);
}
    ```

  2. 將Nitrogen6X上的圖片資料傳回host端OpenSFM的指定位置，OpenSfM/data/下，過程可以用scp或是直接從mnt/rfs/下找(因為NFS root)，如果板子不是用NFS root則不能這麼做:

  3. ```cd ~/OpenSfM/```並且```bin/run_all data/DATASET_NAME```即可利用frame開始進行，這部分可能會花不少時間，相片越多時間幾乎是指數成長，這與相片越多bundle adjustment越困難有關。

  4. 重建完畢後就可以```python -m SimpleHTTPServer```開啟local server，由於OpenSfM本身沒提供GUI因此呈現重建結果是繪製在網頁上，開啟瀏覽器到網址```http://localhost:8000/viewer/reconstruction.html#file=/data/DATASET_NAME/reconstruction.meshed.json.```上就可以看到data/DATASET_NAME中相片所對應的結果，這部分很可惜沒辦法與車子做結合(時間不夠且也沒想到如何將webCam裝在車上用Xbee傳資料)，因此是分開完成，不過結果也證明如果能與車子結合後面所有取frame、重建的部分是沒問題的：

   重建結果：![](https://github.com/brade31919/ee240500/blob/master/Screenshot3.png) 

   路徑上video frame:

   ![](https://github.com/brade31919/ee240500/blob/master/image_1020520.JPG)
   ![](https://github.com/brade31919/ee240500/blob/master/image_3994261.JPG)

## **How To Run**

 * **Boe-Bot室內探測部分:**

   1. ``` sudo simpleide```開啟simpleide並選擇對應的project:Propeller-Boe-Bot-Receiver.side

   2. 將project program至Boe-Bot的EEPROM中，完成後拔除USB傳輸線並先關閉電源

   3. 將XBee.c cross compile為XBee_arm並移至Nitrogen6X上，接著```./Xbee_arm```就會看到receiving data，此時若車子還沒動作，板子並不會做任何繪製動作，這麼作比較方便，等於車子發出命令板子才會開始收訊號。

   4. 將車子擺至欲探勘的環境中，打開電源，車子就會自己開始探測，板子也會開始對應接收data開始繪製地圖。

   5. 實際執行影片: https://youtu.be/Z_m1MYozRb4

 * **Webcam 3D reconstruction部分:**

   1. 在host端啟動qt```~/Qt5.5.1/Tools/QtCreator/bin/qtcreator.sh```

   2. 開啟open qt_opencv_2015.pro project，設定kit configuration to 'ARM Debug'並確認webcam裝在板子上且為/dev/video0/，確認完畢就可以run，開始用webcam掃視欲重建的目標物(只要webcam有改變位置就可以，因為SFM是奠基在moving得重建方法)。

   3. 取得夠多frame後直接停止程式，到Host端的~/Final_project中執行```python 3D.py```此script會幫忙將移動相片資料、建資料夾等動作一次做完。

   4. ```cd ~/OpenSfM/```  ```bin/run_all data/DATASET_NAME```開始重建程序

   5. ```python -m SimpleHTTPServer```開啟local server並到```http://localhost:8000/viewer/reconstruction.html#file=/data/DATASET_NAME/reconstruction.meshed.json.```觀看結果。

   6. 實際前半部操作影片(有點遠):https://www.youtube.com/watch?v=-zUvUJfC-ts

## **Discussion**

   1. 這次Final Project除了webcam無法與車子結合的地方外還有許多小地方可以檢討，首先因為時間緊迫因此並未嘗試servo encoder讓車子走的距離、轉的角度更精確。

   2. 小空間沒有嘗試更複雜的路徑，也許復雜的空間判斷條件會有問題。

   3. XBee在回傳狀態時其實有機率掉bit，而這部分沒有用更好的方法檢查(例如特定時間內沒收滿資料則回傳特定命令要求車子端重傳等等的)

## **Reference**

   OpenSfM:https://github.com/mapillary/OpenSfM

## **Code**

   code的部分全部附在ee240500的code頁面的Final Project中
