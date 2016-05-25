# Lab12 Preview Report 
### Topics
* OpenCV or image processing libraries   
* QT or GUI framework  

### OpenCV or image processing libraries      
* **Introduction**  
OpenCV（開放原始碼之電腦視覺）包含眾多即時電腦視覺功能的函式庫，應用的領域包含影像處理、人機介面(HCI)、物件辨識......等。從英特爾1999年發布OpenCV以來，功能仍正在持續更新與增加中，目前由Willow Garage委託itseez支援，目前最新的版本為2.4.4 (Jan. 2013)，並且超過2500個函式；而OpenCV的發展動機起源於為了讓電腦視覺有更低的門檻，並充分利用 Intel 處理器的運算效能。
  
* **Related parts of our lab**  
OpenCV有定義一些基本結構，像Point、Point2f、Size、Size2f、Rect、RotatedRect、Scalar等，方便我們進行影像處理，這些結構通常都當參數輸入，或是函式內部計算之用。  
Point：2維整數點類別，通常用於影像的座標點，成員有x和y，要是輸入浮點數的話，則四捨五入取整數。  
Size：尺寸類別，成員有width和height，分別表示寬和長(int型態)，可用area()函式得到面積。  
RotatedRect：斜矩形類別，成員有矩形的質心center(Point2f類別)，四周長size(Size2f類別)、旋轉角度angle(float類別)，可用points()函式得到四個頂點。  
Scalar：代表4元素的向量，一般用於像素顏色。  
  
* **Questions about the topic or our lab**  
現在一般市面上做影像處理都是用OpenCV處理嗎？還是有更好的處理軟體呢？

### QT or GUI framework   
* **Introduction**  
Qt 的 Graphics View 是一個用來做大量 2D 物件的繪製、互動、管理的框架（framework）。透過這個架構裡的 Scene、View 和 item 的組合，Graphics View 這個框架可以提供非常有效率、而且方便使用大量物件的 2D 繪製效果；同時，也還支援旋轉、縮放、選取、動畫等等的顯示與互動效果。
* **Related parts of our lab**  
Qt Graphics View 的架構，基本上主要有三種元件：Scene（場景）、View（顯示區域）、Item（場景內的物件）。  
Scene為整個要顯示的場景，它提供了一個標準的介面，來配置、管理場景內的所有物體（item），Qt 預設會採用 Binary Space Partitioning Tree（BSP Tree）來做物件的管理，號稱既使 scene 裡面有上百萬個 item 也可以即時地顯示、互動。  
View實際用來顯示 scene 的 Qt 元件，它本身不包含 item 的資料、而僅只是根據 scene 把所配置好的 item 呈現出來。他也有提供基本的卷軸功能、可以快速地用在大型的 scene 上；如果進一步透過設定 View 的參數，也可以做到縮放、移動等顯示上效果。  
Item為scene 裡面最基本的單元，在 Scene 裡面的物體，都必須要繼承自 QGraphicsItem 這個基礎型別；這些 item 可以支援鍵盤滑鼠的互動、拖曳、item 間的群組、以及 item 間的碰撞偵測等功能。
  
* **Questions about the topic or our lab**  
請問QT和OpenCV有任何關聯嗎？