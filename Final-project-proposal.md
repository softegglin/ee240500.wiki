# Final Project Proposal

### Title
情緒辨識及保全機器人  
(兩個state)
找人─>辨識是否為人─>(若是)開始情緒辨識、(若不是)發出警報直到下次指令執行繼續找人
情緒辨識可以用車子上的LED發亮、車子移動跳舞及蜂鳴器發出音樂來執行。  

### objective  
1. 利用現有的元件整合MCU來實現一些人為想做到的function。  
2. 學習Open CV的程式撰寫，來做一些影像資料的判別及處理。  

###List of software or hardware components
硬體:  
1. sensors：ultra distance、蟑螂腳  
2. output：speaker、七段顯示器、LED  
3. 主要單元：Boe-bot robot with server motor  
軟體：  
1. Open CV  
2. Servo control code    

###Structure of system

a.  
main.c :   
用simpleide的code來控制車子的state，以及各個state需要做到的功能，像是巡邏、警報器、唱歌、跳舞等；除此之外，這份.c檔需要處理接收Xbee的訊號以及回傳Xbee訊號的功能(fdserial_rxChar(xbee)及fdserial_txChar(xbee, ch))，利用ch這個變數來執行各種條件判斷，讓車子做到不同功能。

b.
gesture.py :  
用手勢判斷來代替情緒辨識的功能，用host端執行，基本上和Lab的code一樣，唯一有修改的地方在於由於要傳手勢訊號給Xbee的TX端，所以我們將判別手勢的訊號用及時並連續寫入的方式寫到一個txt檔。

c. 
XBee.c :  
再板子上執行，並且讀取txt檔中的資料，當作TX的訊號再送進main.c當作車子判斷的訊號，並且在確定車子有回傳訊號時，才會再繼續讀取新的txt檔中的資料。



