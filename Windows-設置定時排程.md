# Windows 設置定時排程

* 使用任務排程器設置定時執行

步驟：

## 1 .打開 任務排程器：

按下 Windows + R，輸入 taskschd.msc，然後按 Enter。

在左側選擇 "任務排程器庫"，然後點擊右側的 "創建基本任務"。

在創建任務向導中，填寫任務名稱和描述（例如，Check Disk Space），然後點擊 "下一步"。

## 2 .設定觸發器：

在觸發器選項中選擇適當的執行頻率（每天、每週、每月、一次等）。例如，選擇 "每日" 並設定執行的時間。

## 3 .設定操作：

選擇 "啟動程式"，然後在 程式或腳本 欄位中輸入 PowerShell 路徑（通常是 **C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe**）。

在 添加引數 欄位中，輸入您的 PowerShell 腳本（.ps1）的完整路徑，例如：

```
-File "D:\Code\ps1\Check_C_Drive_Space.ps1"
```

## 4. 完成設置：

點擊 "下一步"，確認設定無誤後，點擊 "完成"。


***

* Poser Shell 叫出工作管理員
```
Start-Process "taskmgr.exe"
```
