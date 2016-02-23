# Lab2 Preview Report
### Topics
* Introduce the process to boot an embedded linux system

* **Introduction**  

   **step1:安裝kermit**  
           kermit是一種檔案傳輸的協議，安裝了kermit最主要的目的便是能讓兩台終端機互相溝通，  
           之後便能使用U-boot讓host直接控制板子，也就是達到俗稱的韌體功能。
  
   **step2:安裝/更新Nitrogen6X中的U-boot**  
           先將U-boot的安裝檔及更新檔藉由host端下載下來，再將Micro SD card中的容量做切割的動作，  
           之後把下載好的檔案call到Micro SD card中，並插入板子中，最後藉由kermit溝通板子及host端，  
           便可以看到U-boot成功安裝的結果，並且板子會自行利用安裝檔做自我更新的動作。

  **step3:設定TFTP server端及設定U-boot中的IP組態**  
          TFTP server可以提供板子的兩個開機檔案:kernel(板子的核心)及rootfs files(板子的檔案總管)，  
          首先安裝完TFTP之後，需要先設定好自動執行TFTP的一些指令，如此一來Ubuntu以後便會自動執行安裝好的service。  
          最後利用U-boot設定板子的網路IP，來取得網路的使用權。

  **step4:將kernel及rootfs正式安裝到板子上，達到板子連接網路的功能**  

* **Related parts of our lab**  
這次的lab主要目的是讓我們了解如何讓板子及host端達到溝通的目的，  
有了這項先備技能之後，以後便可以利用電腦(host端)來控制硬體裝置，  
就像一般市面上常見的嵌入式系統一樣，像是MP3撥放器、冷氣機、或是一些醫療設施─聽診器等，
除此之外，由於現今網路的普及化，嵌入式系統與網路也脫離不了關係，
像是我們可以想像冰箱的電腦系統與超商的電腦系統互相連接，
當冰箱的牛奶喝完時，會自動與超商的電腦溝通，並且作補貨的動作，
因此在這個lab中，我們也學習到一些嵌入式系統中初步的網路設定。

* **Questions about the topic or our lab**  
manual中提到可以用兩種方法來開機，然而利用DRAM的方法由於揮發性記憶體的原因，
板子關掉後會回到原始狀態，這個原始狀態的指的意思不太了解。
