# Lab9 Preview Report 
### Topics
* Programming microcontroller board  

### Programming microcontroller board  
* **Introduction**  
 Propeller processor 晶片是現在市面上最獨特的micro-controller，它不單只是個microprocessor，而是由8個共用資源(像是記憶體、I/O pins)的獨立processor組成，並且，它還能做到一些其他種的microcontroller做不到的事，像是Arduino以及PICs，現在的Propeller processor被廣泛應用於嵌入式系統的應用中。至於規格方面，每個processor有512LONGS的記憶體給獨立個體使用；除此之外，八個processors共同分享額外64K bytes的HUB memory。

* **Related parts of our lab**  
 1. 在啟動 SimpleIDE 後，才會產生奇怪的 TextDevice。這個時候刪掉才有用。若是刪了之後才啟動 SimpleIDE 的話還是會有無法 Compile(找不到Library 的情況發生)  
2. 若沒有先把 Propeller 給接到電腦上的話，SimpleIDE 會找不到/dev/ttyUSB0 所以要先接好。  
[Multicore Approaches]  
注意在這個步驟時，可以拿來放入新的 cog 中跑的 function 有以下限制：  
1.不可以有 parameter 的傳入  
2.不可以回傳任何值  
3.該 function 內所有的指令都必須被包在 while(1)的迴圈中  
4.不可以對 SimpleIDE 的 Terminal 做操作，如 print, scan 都不可以使用  
(如果非得使用的話，要搭配 simpleterm_close()/simperterm_open() 來溝通)  
* **Questions about the topic or our lab**
  Propeller 的內建 Library 是如何與 Propeller 上的周邊硬體互動