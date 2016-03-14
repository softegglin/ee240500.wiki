# Lab1 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  
  微機電系統(MEMS)將機械和電子元件整合在微米級小型結構中。運用半導體與微製程技術，透過微機械加工將所有電子元件、感測器和機械元件整合至一片矽基板。MEMS感測器在許多應用裝置中沿一個或多個軸向測量線性加速度，或者環繞一個或多個軸的角速度作為輸入以控制系統。MEMS加速度計感測器通常利用位置測量介面電路測量物體的位移，然後用類比數位轉換器(ADC)將測量值轉換為數位電子訊號，以便進行數位處理；值得注意的是，加速度計實際測量的是力，而不是加速度；加速度計是藉由檢測施加在其中一個軸向的作用力來間接測量加速度。加速度計常見的檢測方法是電容檢測，而加速度與物體運動產生的電容變化有關，原理簡單來說就是作用力導致物體發生位移，進而發生電容變化，並且將多個電極並聯可獲得更大的電容變化，能更容易檢測到位移。而加速度計現今已廣泛應用於各種領域上，舉凡汽車業、遊戲業、手機業等，都有加速度計的應用。
  
* **Related parts of our lab**  
 FRDM-KL25Z  
* **Questions about the topic or our lab**
 contents   

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 近年來隨著Web 2.0和雲端風潮帶來越來越多的Web應用程式開發需求，網站軟體的規模開始增加，需要加入更多的商業邏輯和功能，導致了整個專案的結構變得十分混雜，不利於團隊合作開發。於是有了Web開發框架的需求，引入完整的物件導向觀念和技術。而所謂的框架就是制定好了一套規範和慣例，讓開發者在該架構下來進行開發。非常多的Web框架都實踐一個叫做MVC的軟體架構設計模式，將軟體分成三個部分：  
 1. Model物件包裝了資料與商業邏輯，例如操作資料庫  
 2. View表示使用者介面，顯示及編輯表單，可內嵌Ruby程式的HTML  
 3. Controller負責將資料送進送出Model，處理從外界(也就是瀏覽器)來的HTTP Request請求，與Model互動後輸出View(也就是HTML)  

  透過MVC模式可以有系統的組織程式碼，並且分離商業邏輯和使用者介面，讓前端與後端開發者可以獨立作業，也讓程式碼有著一致性的結構。而在web框架中，主要的執行步驟如下：  

  1. 瀏覽器發出HTTP request請求  
  2. 負責處理的Controller操作Model資料  
  3. Model存取資料庫  
  4. Controller將得到的資料餵給View樣板  
  5. 回傳最後的HTML成品給瀏覽器  
* **Related parts of our lab**  
 level5
* **Questions about the topic or our lab**
 contents    