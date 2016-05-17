# Lab11 Preview Report 
### Topics
* Short range and low power wireless protocols (e.g., zigbee)    
* AT commands   

### Short range and low power wireless protocols (e.g., zigbee)    
* **Introduction**  
ZigBee是一種無線網路協定，主要由ZigBee Alliance制定，底層是採用 IEEE 802.15.4 標準規範的媒體存取層與實體層。主要特色有低速、低耗電、支援大量網路節點、支援多種網路拓撲。ZigBee也可以運用到家庭環境中，像是不斷增加的家電遙控器，透過ZigBee技術加以整合便能解決問題。該聯盟與IEEE密切合作以保證為市場提供一個整合的、完整的和可互操作的網路。例如，該工作組將提供包括ZigBee軟體層的802.15.4系統互通性測試認證。  

* **Related parts of our lab**  
在本次實驗中，我們使用X-CTU軟體設置XBee裝置的參數，XBee裝置可透過「序列埠通訊軟體」連線，並以AT命令設置參數。或者，採用Digi公司提供的X-CTU軟體設置。新版的X-CTU軟體支援Windows, Mac OS X及Linux系統，請在Digi公司的X-CTU網頁下載並安裝。而XBee的MAC位址分成高（High）、低（Low）兩部份，凡是Digi公司生產的XBee裝置，其高位址一定是0013A200；低位址則是Digi公司設定的唯一值，如上圖的40CA509A。  
  
* **Questions about the topic or our lab**  
實驗中我們使用DL當作連線對象的低位址，那使用DH當作連線對象的高位址，這兩者有何不同？

### AT commands   
* **Introduction**  
AT指令集是由專門發展通訊設備的公司Hayes，所制定出來一套電腦與通訊軟體和數據機間彼此溝通的一套指令，而每個指令都是以「AT」開頭來表示「ATtention」，也就是數據機，而稱為AT指令集。

* **Related parts of our lab**  
在 X-CTU Terminal 視窗裡，共分成兩種操作模式，一是 Command mode，另一則是 Data mode，要操作進入 Command mode 設定時，必須先鍵入”+++”，並且等待 Terminal 視窗顯示回應”ok”，此時 ZigBee 模組才進入 Command mode，ZigBee 模組在進入 Command mode 後，便可使用 AT Command 格式的語法，來對 ZigBee 模組下各種 AT Command。在輸入”+++”命令後與下 AT Command 之間，兩命令相隔時間不能相離太久，約要在 10 秒內完成，否則 ZigBee 模組則會自動離開”+++”這個命令模式外，ZigBee 模組將自動進入 Data mode 裡。  
  
* **Questions about the topic or our lab**  
API command mode和AT command mode以及Data mode有何不同?