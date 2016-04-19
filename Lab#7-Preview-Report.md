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
 debugger和compiler的區別是甚麼？

### System emulator (e.g., QEMU)
* **Introduction**  
 QEMU（簡稱快速仿真器）是一個自由和開放源碼託管虛擬機管理程序執行硬件虛擬化。我們使用的 QEMU 屬於 hardware simulation，亦即使用軟體模擬硬體，因此效率低下是正常的。QEMU 支持多種體系結構，這使得我們甚至可以利用它測試其他平台，如 ARM 下的程序。QEMU 支持兩種操作模式：用戶模式仿真和系统模式仿真。用戶模式仿真允許一個 CPU 構建的進程在另一個 CPU 上執行（執行主機 CPU 指令的動態翻譯並相應地轉換 Linux 系統調用）。系统模式仿真允许對整個系統進行仿真，包括處理器和配套的外圍設備。在 x86 主機系统上仿真 x86 代碼時，使用 QEMU 加速器 可以實現近似本地的性能。這讓我們能夠直接在主機 CPU 上執行仿真代碼（在 Linux 上通過 kernel 模塊執行）。與 QEMU 類似的仿真器是 Bochs。Bochs 是一種機器仿真器，它不僅可以仿真 Intel® 的 i386™、i486™、Pentium®、Pentium Pro 和 Advanced Micro Devices 的 AMD64 CPU，還可以仿真常見 PC 外圍設備，如磁碟、内存、顯示器和網絡設備。Bochs 已被用於仿真 Linux、DOS 和 Windows 95/98/XP/2000/NT® 操作系统。
* **Related parts of our lab**  
 QEMU的特點就是內建GDBSERVER, GDBClient透過stub可以跟QEMU的GDBSERVER交換訊息,所以可以設任意的中斷點在kernel souce的任一個地方,讓使用者觀察cpu register和相關的程式執行狀態。而QEMU也提供執行oprofile的功能，OProfile是Linux内核支持的一種性能分析機制。 它在breakpoints處建立監測點，紀錄被中斷的上下文，由配套的用戶態的工具oprof_start負責在用戶端收集數據，opreport則分析數據並给出分析報告。
* **Questions about the topic or our lab**  
 請問emulator去仿真硬體實作的部分很困難嗎，可以稍微講解一下是如何做到的？