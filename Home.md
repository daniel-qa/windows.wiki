## [Power Shell](https://github.com/daniel-qa/windows/wiki/Power-Shell)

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



## 啟用腳本執行權限

PowerShell 預設可能會限制腳本執行，因此需要修改執行政策：

打開 PowerShell（以管理員身份運行）。

* 執行以下命令以暫時允許腳本執行：

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

* 如果需要永久更改：

```
Set-ExecutionPolicy RemoteSigned
```
（選擇 Y 確認）



## [Bash Bcript](https://github.com/daniel-qa/windows/wiki/Bat-Script)

* **DOS 指令中，如果指令太長而無法在單行中容納，可以使用以下方式進行換行：**

使用換行符號 (^)
在指令的末尾加上換行符號 (^)，然後在下一行繼續輸入指令。例如：

```
C:\>dir ^ 
/w
```


