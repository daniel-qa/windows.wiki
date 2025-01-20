# Power Shell

腳本的字串要用英文，不要用中文，避免編碼問題

* **Check_C_Drive_Space.ps1**

```
# 獲取 C 槽磁碟資訊
$drive = Get-PSDrive -Name C -PSProvider FileSystem

# 檢查 C 槽是否存在
if ($drive) {
    # 計算總大小和剩餘空間百分比
    $totalSpace = $drive.Used + $drive.Free
    $freePercent = ($drive.Free / $totalSpace) * 100

    # 列印 C 槽資訊
    Write-Host "名稱: $($drive.Name)"
    Write-Host "可用空間: $([math]::round($drive.Free / 1GB, 2)) GB"
    Write-Host "總大小: $([math]::round($totalSpace / 1GB, 2)) GB"
    Write-Host "剩餘空間百分比: $([math]::round($freePercent, 2))%"

    # 如果剩餘空間少於 10%，印出警告
    if ($freePercent -lt 10) {
        Write-Host "警告: C 槽剩餘空間少於 10%！請考慮清理磁碟空間。" -ForegroundColor Red
    }
} else {
    Write-Host "找不到 C 槽的磁碟資訊！請確認 C 槽是否存在。" -ForegroundColor Yellow
}
```
* 腳本說明：

計算剩餘百分比：通過 $drive.Free 和 $drive.Used + $drive.Free 計算剩餘空間的百分比。

顏色提示：在剩餘空間不足 10% 時，輸出紅色警告以引起注意。

容錯處理：如果找不到 C 槽，也會提示用戶檢查。

* **.ps1 是 PowerShell 腳本檔案的副檔名。這是執行 PowerShell 指令碼的標準格式，Windows 系統會識別這類檔案並用 PowerShell 運行它們。**


## 運行腳本

將腳本文件存放在方便的位置，例如 C:\Scripts\Check_C_Drive_Space.ps1。

* 打開 PowerShell，導航到腳本所在的文件夾：

```
cd C:\Scripts
```

* 運行腳本：

```
.\Check_C_Drive_Space.ps1
```
***

* 查看及設定 Poser Shell 編碼

```
[Console]::OutputEncoding
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```

* PowerShell 中的比較運算符


-lt 是 PowerShell 中的一個 比較運算符，表示 "less than"（小於）。

在 PowerShell 中，您可以使用這些運算符來比較數值、字符串等。這些比較運算符用於條件判斷，像是 if 語句中，來確定某個條件是否成立。

常見的比較運算符：

```
-eq: 等於 (Equal)
-ne: 不等於 (Not Equal)
-gt: 大於 (Greater Than)
-lt: 小於 (Less Than)
-ge: 大於或等於 (Greater Than or Equal)
-le: 小於或等於 (Less Than or Equal)
```
