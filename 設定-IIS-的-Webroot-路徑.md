# 設定 IIS 的 Webroot 路徑

> 一般在這個位置 "C:\inetpub\wwwroot"

![](https://github.com/daniel-qa/windows/blob/main/PIC/IIS_Webroot.png?raw=true)

## 使用 IIS 管理員圖形界面

### 1 .打開 IIS 管理員：

按下 Win + R，輸入 inetmgr，然後按 Enter。這會打開 IIS 管理員。
或者，您可以在「開始」菜單中搜尋 IIS 並點擊 Internet Information Services (IIS) 管理器。

### 2 .選擇站點：

在左側「連線」面板中，展開您的伺服器節點，然後選擇 網站。
找到並選擇您要更改的網站。

### 3 .更改 WebRoot：

在右側面板中，點擊 "基本設定"。

在「基本設定」窗口中，您會看到「物理路徑」欄位，這是當前 WebRoot 的路徑。

點擊 "瀏覽..."，選擇新位置的文件夾，或直接輸入新的路徑。

確認修改並點擊 確定。

### 4 . 重新啟動站點：

回到 IIS 管理員，右鍵點擊您的網站名稱，然後選擇 重新啟動。