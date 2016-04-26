# Lab8 Preview Report 
### Topics
* Linux device driver
* GPIO and I2C

### Linux device driver
* **Introduction**  
  顧名思義，裝置要能被控制，就必須要有可以控制它的程式，但由於linux的space分為kernel level與user level，所以當一般應用程式與硬體裝置有需要互動時，則需要透過device node來作媒介溝通，然而有媒介卻還不夠，需要有可以跟device node溝通的媒介，所以驅動程式就上場了。驅動程式大致分為Block Device Driver和Character Device Driver兩類。而Block Device Driver是以固定大小長度來傳送轉移資料；Character Device Driver是以不定長度的字元傳送資料。且所連接的Devices也有所不同，Block Device大致是可以隨機存取(Random Access)資料的設備，如 硬碟機或光碟機；而Character Device剛好相反，依循先後順序存取資料的設備，如印表機、終端機等皆是。 
* **Related parts of our lab**  
 Scull(Simple Character Utility for Loading Localities)的作用是“讓使用者可把一塊記憶區當成字元裝置來使用”，也就是scull所驅動的目標裝置是一塊記憶區，scull所模擬出的每一種裝置，分別由不同類型的模組予以實現(相同的machine差別在於policy的不同)─像是scull0~scull3便是由四個記憶區所構成的裝置。而在建立device node時(sudo mknod /dev/scull0 c 250 0)，前面的數字代表主編號(major number)、後面的數字代表次編號(minor number)；主編號代表裝置所配合的驅動程式，當核心收到open()系統呼叫時，就是依據“主編號”來選擇驅動程式，而驅動程式以次編號來辨認同類裝置的個體，核心本身用不到，只有驅動程式自己才知道次編號的意義；最後，c是裝置類型中的char driver的特殊檔。
  
* **Questions about the topic or our lab**
 1. 在scull的device中有scull、sculla、scullp、scullc......等，請問彼此有甚麼差異。
 2. lab有個地方要我們改main.c的code，可是並沒有在main.c中找到scull_read()及scull_write()的function。

### GPIO and I2C
* **Introduction**  
   GPIO(General purpose input/output)主要的用途為供使用者由程式控制自由使用，如當clk generator, chip select, data input, data output 等等。GPIO(General Purpose I/O)：也可以說成User-Programmable General-Purpose I/O，也就是可以依照需求，將GPIO當成IO Input 或是IO Output或是Input+Output(雙向)。  
   I2C是由 Philips公司發明的一種串行數據通信協議，僅使用兩根信號線：SerialClock（簡稱SCL）和SerialData（簡稱SDA）。I2C 是總線結構，1個Master，1個或多個Slave，各Slave設備以7位地址區分，地址後面再跟1位讀寫位，表示讀（=1）或者寫（=0）。  

* **Related parts of our lab**  
 Device Tree Blob是一個數據結構，用於描述的硬件，這源於開放固件。數據結構可以容納任何類型的數據作為內部這是一個樹命名節點和性能。device tree的基本單元是node。這些node被組織成樹狀結構，除了root node，每個node都只有一個parent。一個device tree文件中只能有一個root node。每個node中包含了若干的property/value来描述該node的一些特性。
* **Questions about the topic or our lab**  
DIDO板子是甚麼東西，數位信號輸入及數位信號輸出的板子嗎，在lab中用到的主要用途是什麼？