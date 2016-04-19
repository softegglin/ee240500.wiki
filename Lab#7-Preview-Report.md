# Lab7 Preview Report 
### Topics
* Source code debugger
* System emulator (e.g., QEMU)

### Source code debugger
* **Introduction**  
 source code debugger是一種用於偵錯其它程式的電腦程式及工具。能夠讓程式碼在指令組模擬器（ISS）中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯。當開發的進度遇到瓶頸或找不出哪裡有問題時，這技術將是非常有用的。但是將程式運行在debugger之下，這將比直接在運作的平台以及處理器上執行還要來得慢。典型的除錯器通常能夠在程式執行時擁有以下這些功能，例如單步執行（single-stepping）、利用中斷點（breakpoint）使程式遇到各種種類的事件（event）時停止（breaking）（一般用於使程式停止在想要檢查的狀態）、以及追蹤某些變數的變化。有些除錯器也有能力在想要除錯的程式在執行狀態時，去改變它的狀態，而不僅僅只是用來觀察而己。一般來說，hardware breakpoints的速度會比software breakpoints快速，然而software breakpoints由於沒有硬體架構的限制，因此會較具有彈性，舉例來說：x86 hardware只有4個breakpoints。
* **Related parts of our lab**  
 gdb 是一個命令列模式的 debugger。 如果你寫的程式用的是 C, objective C, C++, Fortran, Pascal, Ada, ... 等等語言, 而且採用的編譯器來自 gnu, 就可以拿 gdb 來除錯。 啟動gdb後，便進入到交互模式，gdb有許多好用的交互命令：   
(gdb) list：用來查看源代碼  
(gdb) br：用來設置breakpoints  
(gdb) r：啟動編程  
(gdb) p：查看變數  
(gdb) n：編程下一行
(gdb) step：與next不同，若執行一個function，step將會追到function裡面執行  
(gdb) q：結束gdb  

* **Questions about the topic or our lab**
 contents   

### System emulator (e.g., QEMU)
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents    