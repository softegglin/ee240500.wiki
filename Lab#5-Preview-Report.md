# Lab5 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  
  微機電系統(MEMS)將機械和電子元件整合在微米級小型結構中。運用半導體與微製程技術，透過微機械加工將所有電子元件、感測器和機械元件整合至一片矽基板。MEMS感測器在許多應用裝置中沿一個或多個軸向測量線性加速度，或者環繞一個或多個軸的角速度作為輸入以控制系統。MEMS加速度計感測器通常利用位置測量介面電路測量物體的位移，然後用類比數位轉換器(ADC)將測量值轉換為數位電子訊號，以便進行數位處理；值得注意的是，加速度計實際測量的是力，而不是加速度；加速度計是藉由檢測施加在其中一個軸向的作用力來間接測量加速度。加速度計常見的檢測方法是電容檢測，而加速度與物體運動產生的電容變化有關，原理簡單來說就是作用力導致物體發生位移，進而發生電容變化，並且將多個電極並聯可獲得更大的電容變化，能更容易檢測到位移。而加速度計現今已廣泛應用於各種領域上，舉凡汽車業、遊戲業、手機業等，都有加速度計的應用。
  
* **Related parts of our lab**  
 本次的lab我們使用kl25_sensors.c的程式碼擷取加速器偵測到的資料，並且使用sensors-RGraph.html將資料載入，值得注意的是在sensors-RGraph.html中是使用AJAX的方式來形成；傳統的網頁每次使用者向web伺服器傳送請求時，伺服器接收並處理完之後，會回傳一個全新的網頁，然而常常回傳前後兩者的HTML碼是差不多的，因此這個做法會浪費大量的頻寬，導致網頁介面的回應常常比主機端慢上許多；與此不同，AJAX只向伺服器取回必須的資料(有做到更動的資料)，所以在伺服器以及瀏覽器之間交換的資料大量減少，因此伺服器回應的速度相對地提升許多。順帶一提的是，由於AJAX在用戶端是採用JavaScript處理來自伺服器的回應，因此AJAX的使用者需要允許Javascript在瀏覽器上執行。
* **Questions about the topic or our lab**
 contents   

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 近年來隨著Web 2.0和雲端風潮帶來越來越多的Web應用程式開發需求，網站軟體的規模開始增加，需要加入更多的商業邏輯和功能，導致了整個專案的結構變得十分混雜，不利於團隊合作開發。於是有了Web開發框架的需求，引入完整的物件導向觀念和技術。而所謂的框架就是制定好了一套規範和慣例，讓開發者在該架構下來進行開發。非常多的Web框架都實踐一個叫做MVC的軟體架構設計模式，將軟體分成三個部分：  
 1. Model物件包裝了資料與商業邏輯，例如操作資料庫  
 2. View表示使用者介面，顯示及編輯表單，可內嵌Ruby程式的HTML  
 3. Controller負責將資料送進送出Model，處理從外界(也就是瀏覽器)來的HTTP Request請求，與Model互動後輸出View(也就是HTML)  

  透過MVC模式可以有系統的組織程式碼，並且分離商業邏輯和使用者介面，讓前端與後端開發者可以獨立作業，也讓程式碼有著一致性的結構。
* **Related parts of our lab**  
 level5
* **Questions about the topic or our lab**
 contents    