# WSL（Windows Subsystem for Linux）


## WSL（Windows Subsystem for Linux） [#](https://learn.microsoft.com/zh-tw/windows/wsl/basic-commands)

WSL（Windows Subsystem for Linux）是在Windows上运行的，但它**提供了一个Linux环境**，所以使用 #!/bin/bash 是完全合适的。

Windows 子系統 Linux 版 （WSL） 是 Windows 的一項功能，可讓您在 Windows 電腦上執行 Linux 環境，而不需要個別的虛擬機或雙開機。 WSL 的設計目的是為想要**同時使用 Windows 和 Linux** 的開發人員提供順暢且具生產力的體驗。

步骤1：启动WSL
打开Windows命令提示符或PowerShell，然后启动WSL：
```
wsl
```
```
wsl --list  查詢
wsl --status 查詢
wsl --shutdown
```
这将打开WSL终端。

chmod +x example.sh

* example.sh

```
#!/bin/bash

# 定义一个变量
greeting="Hello, World!"

echo $LANG

# 输出变量的值
echo $greeting

# 获取当前日期并存储到变量中
current_date=$(date)

# 输出当前日期
echo "Current date and time: $current_date"
```