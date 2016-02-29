# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake

### Cross-compiler tool chains 
* **Introduction**  
 在軟體的開發過程中，一般會先寫出原始碼再用編譯器將其編譯为目標文件，然後用連接器  
 將目標文件以及相關的函式庫連接在一起，最终生成可執行文件，即可以在目標系统（CPU)  
 上運行的程序。而cross compiler是在某個工作環境中產生另一個工作環境所能執行程式的  
 工具軟體，例如：在微軟的Windoes平台上產生Linux平台上所能執行的程式，或者在x86的  
 電腦硬體環境編譯出可以在ARM平台上可以執行的程式。我們在此所要建造的cross compiler  
 環境是屬於後者，編譯完的程式是給其它硬體架構的機器執行。  

* **Related parts of our lab**  
 為何需要cross compiler呢？不能直接用原生平台(例：ARM)來編譯嗎？  
 由於Compiler是一個很大的程式，需要快速運算以及較多的資源，何況在一般的嵌入式系統  
 以ARM擔任CPU的架構下，記憶體容量是十分有限的；所以比較可行的方法是：在X86 PC環境裏  
 編輯程式，然後使用Cross Compiler去編譯出適合ARM-CPU裡執行的目的碼。  
 
* **Questions about the topic or our lab**  
 為了節省成本，在嵌入式系統板子上使用了記憶體容量小的ARM CPU，然而利用cross compiler  
 便可以輕鬆的處理掉編譯時間的問題，可謂是在硬體及軟體方面都達到high performance，  
 請問使用cross compiler並不會有其他的trade off嗎？  

### CMake  
* **Introduction**  
 CMake的用途是能通過一系列的程式碼和相關的配置来生成需要的編譯器平台上的項目文件。譬如，  
 如果一個項目需要在Windows上用VS編譯，在Linux上用make編譯，在OS X上用XCODE編譯，按以前  
 的做法是在整個項目文件裡看三個目錄，分别放置VS的sln文件，Linux的makefile，OS X的XCODE，  
 然後讓不同需求的人到相應的目錄用自己需要的工程文件。有了CMake以後，就不需要這三個目錄了，  
 只要有一個给CMake讀的文件，然後CMake的UI上會需要用戶選擇目標平台，這样CMake就會生成目標  
 平台上的工程文件。  

* **Related parts of our lab**  
 在前面，我們已經透過cross compiler讓程式碼成功在x86的CPU下進行編譯，在安裝完Cmake的程式  
 之後，便能更有效率地找到路徑，與make中設置path的方式相比，cmake对路径的設置要容易方便得多，  
 也更加靈活，特别是在跨平台編譯的时候，這一點顯得更加明顯。
* **Questions about the topic or our lab**  
 安裝Cmake的主要原因是因為板子和host端的作業系統不相同的原因嗎？