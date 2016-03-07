# Lab4 Preview Report 
### Topics
* Network file systems (do not limited to NFS only)

### Network file systems
* **Introduction**  
 NFS的功能是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案。可以簡單的將他看做是一個檔案伺服器(file server)，這
 個NFS伺服器可以讓你的PC來將網路遠端的NFS伺服器分享的目錄，掛載到本地端的機器當中，在本地端的機器看起來，那個遠端主機的目錄就好像是 
 自己的一個磁碟分割槽一樣 (partition)。而NFS有以下幾個好處：  
 1. 本地工作站使用更少的磁碟空間，因為通用的數據可以存放在一台機器上並且可以藉由網路得取。
 2. 用戶不必在每個網路上機器中都有一個home的目錄。Home目錄可以被放在NFS server上，並且在網路上是隨時可以得到的。
 3. CDROM和Zip之類的存儲設備可以在網路上面被别的機器使用。如此一來，可以減少整個網路上的可移動介質設備的數量。

 NFS須依賴於RPC（remote procedure call遠端程序呼叫）的協定來進行：  
 RPC最主要的功能是指定每個NFS功能所對應的埠口(port)，並且傳遞訊息給客戶端，讓客戶端可以連接到正確的埠口。當server在啟動NFS时會隨機 
 取用數個埠口（小於1024），並主動向RPC註冊，因此RPC可以知道每個埠口對應的NFS功能，然后RPC固定使用port111来監聽客戶端的需求並應答客 
 戶端的正確埠口。

启动NFS之前，RPC就要先启动，否则NFS会无法向PRC注册，另外PRC若重新启动则原来注册的端口数据就会不见，因此PRC重新启动之后，它管理的所有程序都需要重新启动来重新向PRC注册！ 
* **Related parts of our lab**  
 NFS的設定內容跟其他Server比較起來算是簡單許多的，  
 主要在/etc/export下設定，其設定格式如下：
 
 **分享目錄　允許存取的來源端主機名稱或IP位址(權限參數 1, 權限參數 2,…)　…**

 因此，client端也可以使用主機名稱作為允許存取的來源端，ex：*.paching.com.tw  
 至於權限參數中的no_root_squash，表示開放用戶端使用root身份來操作伺服器的檔案系統  
 NFS設定格式是可以並行的，像是：
 
 **/home/public  192.168.100.0/24(rw)    *(ro)**
 表示除了IP是在192.168.100.0/24的網段的用戶具有讀寫的權限，而其他用戶只有讀取的權限。
 

   
* **Questions about the topic or our lab**
 contents   