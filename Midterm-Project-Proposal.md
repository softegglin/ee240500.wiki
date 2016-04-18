# Midterm Project Proposal

### Title
會跳舞的車車(利用網頁音樂遊戲，讓車車跟著移動跳舞)  

### objective
1. 學習如何寫javascript來製作網頁遊戲(目前想用太鼓達人的介面)，其中包含背景、音樂的讀取、拍點的移動。
2. 學習如何結合板子、三軸加速度以及網頁，將三軸加速度計有打到的分數記錄在網頁上(紅色的拍子利用上下揮動的方式，藍色的拍子利用左右揮動的方式，大顆的拍子利用更快速地揮動達到)；當分數到達一定的程度時，網頁的背景會變得更加活潑有趣。
3. 未來期待可以結合車子的應用，將遊戲打到的節拍所得的數據回傳給板子，再經由板子將資料傳給車子，讓車子動起來跳舞；另外一個想法則是，先制定一個可以配合迷宮的音樂，當音樂要打擊到一定的拍子以上，車子才會成功地走出迷宮。

###List of software or hardware components
硬體:  
1. Nitrogen 6x board  
   -CPU(ARM Cortex™-A9, 4cores, 1GHz)  
   -Memory(512MB-2GB DDR3的RAM, 2MB serial NOR flash)  
   -Display(不一定會用到)  
2. 三軸加速度計(FRDM-KL25Z)  
軟體:   
1. Ubuntu  
2. linux  
3. javascript  
4. ethernet  
5. C語言  

###Setting up the system
a. Cross compile the kl25z_sensor.c  
   $ arm-linux-gnueabihf-gcc -O3 -o kl25_sensors kl25_sensors.c –lm  
b. Copy the whole project directory to the /mnt/rfs/www/pages/  
   $ sudo cp /My_project_directory_path /mnt/rfs/www/pages/  
c. Connect the sensor board(FRDM-KL25Z) to the host board(Nitrogen6x) through the USB-OTG cable.  
d. Use the ssh to login the Nitrogen6x  
   $ sudo ssh root@192.168.1.37(this board IP may change)  
e. Go to the project directory, and execute the cross-compiled C program(kl25z_sensors)  
   root@nitrogen6x# cd /www/pages  
   root@nitrogen6x# ./kl25_sensors 0 /dev/ttyACM0  
   (The USB-port might not be /dev/ttyACM0 here, use the command root@nitrogen6x# ls /dev to check the port name or use   “tab” to auto-select  the USB-port.)  
f. After the terminal print : Start measuring……, it is successful to load FRDM-KL25Z data. Use the Ubuntu FireFox browser 
   to start the web application : 192.168.1.37/index.html  

###Movement definition and performaned function
HTML
上方會有移動的beat，用來作為input訊號。  
右下角會有車子跳舞的狀態，當打到對應的beat，會有不同的動作。  
左下角會有車子走迷宮的狀態，當打到對應的beat，會有不同的行走方向。  

FRDM-KL25Z  
向左右傾斜(x): 網頁上的車子左右晃動，並且車子在迷宮中向左右行走  
向上下傾斜(y): 網頁上的車子上下跳動，並且車子在迷宮中向前行走  
往下加速移動(z): 網頁上的車子旋轉移動  

###Game control flow(Javascript)
hand in next week!
