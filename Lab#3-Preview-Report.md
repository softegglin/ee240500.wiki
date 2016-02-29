# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake

### Cross-compiler tool chains 
* **Introduction**  
 在軟體的開發過程中，一般會先寫出原始碼再用編譯器將其編譯为目標文件，然後用連接器  
 將目標文件以及相關的函式庫連接在一起，最终生成可執行文件，即可以在目標系统（CPU）   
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