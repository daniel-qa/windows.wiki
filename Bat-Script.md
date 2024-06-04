# Bat Script


```
@echo off
REM 替換 "your_script.py" 為你的Python腳本文件路徑
set SCRIPT_PATH=your_script.py

REM 使用管理員權限運行Python腳本
powershell -Command "& { Start-Process cmd -ArgumentList '/c python \"%SCRIPT_PATH%\"' -Verb RunAs }"

```