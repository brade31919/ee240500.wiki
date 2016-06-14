# **網頁走迷宮遊戲**

## **Basic Idea**

 由於期中要是期末的prototype，因此我的想法是利用三軸加速器做為控制裝置，在網頁上遙控一物體走一個封閉的環境，並在走的過程中畫下軌跡。

## **Hardware Requirement**

 * Nitrogen6X: 負責接收車子回傳之資料做處理，完成傳回host端，如果板子效能不足則傳回host端處理。
 * Host: 接收板子送回的資訊並繪製於網頁上。
 * 三軸加速器：用來量測加速度並且透果C code轉換成對網頁上物體的指令。

## **Software**

 * javascript: 於host端透過接收的資訊加以整理、呈現於網頁上。
 * lighttpd: Nitrogen6x端建立http server傳輸資訊。
 * C code: 處理接收到的資料。

## **How to implement**

 1. 利用三軸加速器的資料與老師提供的sample code，我們可以適當的定義出不同動作的指令，在此project的定義為左右傾斜對應到左右轉，傾斜角度越大轉得越快；觸控板的觸碰剛好左右分為負值、正值，因此正值對應車子加速，負值對應車子減速，減到速度為負時則為倒車行為；加速器的前傾對應的是娛樂功能"閃現"，只要前方沒有障礙物，前傾大於45度時車子會往前瞬移一段距離，牆不夠厚時可以穿越，每次使用後有10秒冷卻時間；後傾對應到煞車，當後傾45度時，車子速度會直接歸0，在撞到牆時欲直接倒退比起使用減速快很多。

 2. 網頁上利用javascript以自己畫的圖作為背景，白色的部分是可以行走的，而非白色部分則都對應到障礙物，利用javascript可以檢查車子的所有方向是否有碰到障礙物，若有則將會無法移動，必須原路後退後轉向，與一般走迷宮不同的是我們的車子是可以任一角度旋轉的，並不局限於上下左右，也因此增加不少真側邊緣是否有碰到牆的難度。

    迷宮圖片:
    ![](https://github.com/brade31919/ee240500/blob/master/maze2.png)

    javascript偵測邊緣演算法：
    
    加上旋轉角度後有相當多參數得計算
    ```
       function canMove2(new_x,new_y){
        var p1x;
        var p1y;
        var p2x;
        var p2y;
        var p3x;
        var p3y;
        var p4x;
        var p4y;
        var ratio = 0.1;
        var s=10000;
        line1x = [];
        line1y = [];
        line2x = [];
        line2y = [];
        line3x = [];
        line3y = [];
        line4x = [];
        line4y = [];
        p1x = new_x+((car.width-s)*ratio/2)*Math.cos(Math.PI/180 * angle1);
        p1y = new_y+((car.width-s)*ratio/2)*Math.sin(Math.PI/180 * angle1);
        p2x = new_x+((car.height-s)*ratio/2)*Math.cos(Math.PI/180 * angle1);
        p2y = new_y+((car.height-s)*ratio/2)*Math.sin(Math.PI/180 * angle1);
        p3x = new_x-((car.width-s)*ratio/2)*Math.cos(Math.PI/180 * angle1);
        p3y = new_y-((car.width-s)*ratio/2)*Math.sin(Math.PI/180 * angle1);
        p4x = new_x-((car.height-s)*ratio/2)*Math.cos(Math.PI/180 * angle1);
        p4y = new_y-((car.height-s)*ratio/2)*Math.sin(Math.PI/180 * angle1);
        for(var i=0;i<=10;i+=1){
            line1x[i] = 0.1*i*(p2x-p4x) +p4x+((car.width-s)*ratio/2)*Math.cos(Math.PI/180 * angle);
            line1y[i] = 0.1*i*(p2y-p4y) +p4y+((car.width-s)*ratio/2)*Math.sin(Math.PI/180 * angle);
            line2x[i] = 0.1*i*(p1x-p3x) +p3x+((car.height-s)*ratio/2)*Math.cos(Math.PI/180 * angle);
            line2y[i] = 0.1*i*(p1y-p3y) +p3y+((car.height-s)*ratio/2)*Math.sin(Math.PI/180 * angle);
            line3x[i] = line1x[i]-2*((car.width-s)*ratio/2)*Math.cos(Math.PI/180 * angle);
            line3y[i] = line1y[i]-2*((car.width-s)*ratio/2)*Math.sin(Math.PI/180 * angle);
            line4x[i] = line2x[i]-2*((car.height-s)*ratio/2)*Math.cos(Math.PI/180 * angle);
            line4y[i] = line2y[i]-2*((car.height-s)*ratio/2)*Math.sin(Math.PI/180 * angle);
        }
        var move=1;
        for(var i=0;i<=10;i+=1){
            if((line1x[i]>=boundw)||(line2x[i]>=boundw)||(line3x[i]>=boundw)||(line4x[i]>=boundw)){
                move = 0;
            }
            if((line1x[i]<0)||(line2x[i]<0)||(line3x[i]<0)||(line4x[i]<0)){
                move = 0;
            }
            if((line1y[i]>=boundh)||(line2y[i]>=boundh)||(line3y[i]>=boundh)||(line4y[i]>=boundh)){
                move = 0;
            }
            if((line1y[i]<0)||(line2y[i]<0)||(line3y[i]<0)||(line4y[i]<0)){
                move =0;
            }
        }
        if(move===1){
            x = new_x;
            y = new_y;
        }


    }
```
    
    偵測3軸加速器資料並決定指令的c code:
    ```
    int leftrotate(float push,float x,float y,float z,float the){
    if(y>1000 && the>5 && the<20)
    {
        return 1;
    }
    else if(y>1000 && the>=20 && the<30)
    {
        return 2;
    }
    else if(y>1000 && the>=30 && the<40)
    {
        return 3;
    }
    else if(y>1000 && the>=40)
    {
        return 4;
    }


    else    return 0;
}
int rightrotate(float push,float x,float y,float z,float the){
    if(y<-1000 && the>5 && the<20)
    {
        return 1;
    }
    else if(y<-1000 && the>=20 && the<30)
    {
        return 2;
    }
    else if(y<-1000 && the>=30 && the<40)
    {
        return 3;
    }
    else if(y<-1000 && the>=40)
    {
        return 4;
    }

    else    return 0;
}
double speedestimate(float push,float x,float y,float z,float the,double v){
    //double v;
    double ratio=0.1;
    if(x<-3000 && the >=40){
        v=0;
    }
    else
    {
        if(push>0.5 && push<1){
            v=v+ratio;
        }
        else if(push<0.5 && push>0){
            v=v-ratio;
        }
        else v=v;
    }
    return v;
}
int flash(float x,float the){
    if(x>3000 && the>=40){
        return 1;
    }
    else
    {
        return 0;
    }
}
```



 3. 板子上有已經寫好的c code會不斷接收三軸加速器的資料，並且不斷寫入txt檔中，而javascript則會讀取此檔案以產生對應的反應，由於讀檔、寫檔或網路傳書都會造成延遲、不同步，因此這部分操控上延遲相當嚴重。

## **Demo Video**

  由於當天才錄的因此只有大概怎麼玩，解說較不詳盡，閃現功能最後才有做出來，前面應該是因為牆太後判定無法穿越：
  https://youtu.be/b6HPRcfVf7w
  


## **Discussion**

 1. 3軸加速器的延遲還是很難解決

 2. 對網頁語言其實還是沒有很了解也因此美工這些並沒有做得很好(雖然不是重點)

 3. 有時間的話應該要嘗試看看偵測車子即將要碰到的障礙物等等的，並且將偵測結果繪製在另一張圖上，這樣能更貼近期末的prototype。

## **Code**

 code的部分全部附在ee240500的code頁面的Midterm_Project中

 