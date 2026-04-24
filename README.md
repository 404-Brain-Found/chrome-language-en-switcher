# Set Chrome Display Language to English

A simple Windows batch script that automatically changes **Google Chrome's display language to English (en-US)** by editing Chrome’s **Local State** file.

Created by **404 Brain Found**  
📺 YouTube: [https://www.youtube.com/@404BrainFound-T](https://www.youtube.com/@404BrainFound-T)

---

## Features

- Closes Chrome if it is currently running
- Checks whether Chrome profile data exists
- Creates a backup of the **Local State** file before making changes
- Updates Chrome display language to **English (en-US)**
- Restores backup automatically if something goes wrong

---

## Script

```bat
@echo off
title Set Chrome Display Language to English

echo ===================================================================
echo   Setting Chrome Display Language to English - By 404 Brain Found
echo ===================================================================
echo.

:: Close Chrome if running
taskkill /F /IM chrome.exe /T >nul 2>&1
if %errorlevel% == 0 (
    echo [INFO] Chrome was running and has been closed.
    timeout /t 2 /nobreak >nul
) else (
    echo [INFO] Chrome is not currently running.
)

:: Define Chrome's Local State file path
set "LOCAL_STATE=%LOCALAPPDATA%\Google\Chrome\User Data\Local State"

:: Check if Chrome profile exists
if not exist "%LOCAL_STATE%" (
    echo.
    echo [WARNING] Chrome profile not found at:
    echo           %LOCAL_STATE%
    echo           Please launch Chrome at least once before running this script.
    pause
    exit /b 1
)

:: Backup the Local State file
copy "%LOCAL_STATE%" "%LOCAL_STATE%.bak" >nul 2>&1
echo [INFO] Backup created: Local State.bak

:: Use PowerShell to update the language setting in the JSON file
echo.
echo [INFO] Updating language settings...

powershell -NoProfile -ExecutionPolicy Bypass -Command ^
    "$path = '%LOCAL_STATE%';" ^
    "$json = Get-Content $path -Raw | ConvertFrom-Json;" ^
    "$json.intl | Add-Member -Force -MemberType NoteProperty -Name 'app_locale' -Value 'en-US';" ^
    "$json | ConvertTo-Json -Depth 20 | Set-Content $path -Encoding UTF8;" ^
    "Write-Host '[SUCCESS] Language set to English (en-US).'"

if %errorlevel% == 0 (
    echo.
    echo ============================================
    echo   Done! Chrome will now open in English.
    echo   You can change the language anytime via:
    echo   Chrome Settings ^> Languages
    echo ============================================
) else (
    echo.
    echo [ERROR] Failed to update language settings.
    echo         Restoring backup...
    copy "%LOCAL_STATE%.bak" "%LOCAL_STATE%" >nul 2>&1
    echo         Backup restored.
)

echo.
pause
