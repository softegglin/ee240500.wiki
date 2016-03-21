# Lab6 Preview Report 
### Topics
* Root file system build tools

### Root file system build tools
* **Introduction**  
    Yocto Project是一個用來協助建立Linux嵌入系統的專案，Yocto專案包含建立客製Linux發行版本的各種工具，它提供了一些模板、工具和方法，讓對Linux嵌入系統不熟的人也可透過這個工具來建立自已的Linux發行版本。該項project由linux基金會在2010年宣布，2011年3月Yocto Project向原本就有相同目標的OpenEmbedded看齊。如今，Yocto Project的兩大主要组件由Yocto Project和OpenEmbedded一起維護，這兩個組件是BitBake和 OpenEmbedded-Core，前者是構建引擎，後者是運形構建過程所使用的一套核心配方 (recipe)。  
    而嵌入式系統大概是Linux在這20年來發展和應用最有優勢的領域，隨著使用Linux嵌入系統的智慧型手機、平板電腦和物聯網的興起，都促使Linux 在嵌入系統的無可取代性，所以，加速 Linux 嵌入系統的應用和降低入門門檻，對 Linux 基金會來說，應該是提高 Linux 市佔最快也最有發展性的方向。

* **Related parts of our lab**  
  bitbake是一種軟體組建自動化的工具程式，像所有的build工具一樣(譬如make，ant，jam)控制如何去構建系统並且解决構建依賴。但是又區別於功能單一的工程管理工具(比如make)，bitbake不是基于把依賴寫死了的makefile，而是收集和管理大量之間沒有依賴關係的描述文件，然後自動按照正確的順序來進行構建。有了bitbake後，OE(OpenEmbedded)便可以解決交叉編譯以及解決package之間的依賴關係。
* **Questions about the topic or our lab**  
  lab中提到的dependency tree(依賴關係樹)是什麼？很重要嗎？如果不用bitbake處理這些具有依賴關係的packet，會發生甚麼嚴重的後果嗎？