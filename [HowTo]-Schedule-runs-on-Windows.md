# 🕹️ How to Schedule Free Games Claimer Script on Windows (Batch Version)

This guide helps you install and configure the `free-games-claimer` project using a robust `fgc.bat` batch script with support for multiple users, `.env` files, Playwright setup, and Windows Task Scheduler.

---

## 🧰 1. Install Requirements

Install the latest versions of Git and Node.js.

### ✅ Preferred method: [Microsoft WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/)

```cmd
winget install "git.git" --accept-source-agreements --silent --disable-interactivity
winget install "Node.js" --accept-source-agreements --silent --disable-interactivity
```

Or install manually:

* [Git for Windows](https://git-scm.com/downloads)
* [Node.js](https://nodejs.org/en/download/package-manager)

---

## 📁 2. Select Working Directory

Choose where the project and data will live. This example uses:

```
%userprofile%\Documents\Git\FGC
```

---

## 🧱 3. Create Folders and Clone Repository

Open CMD (search `CMD` in 🪟 Start Menu) and run:

```cmd
mkdir %userprofile%\Documents\Git
mkdir %userprofile%\Documents\Git\FGC
cd %userprofile%\Documents\Git\FGC
git clone https://github.com/vogler/free-games-claimer.git
```

---

## 📦 4. Create `GLOBAL_VARIABLES.env`

Inside `FGC` folder, create a file named `GLOBAL_VARIABLES.env`. It must contain at least this line:

```env
USERS_LIST=User1 User2
```

Optional additional global settings:

```env
SHOW=1
TIMEOUT=360
GIT_BRANCH=main
```

---

## 👤 5. Create Per-User Environment Files

You can skip this step, if you log in manually.

For each user in `USERS_LIST`, create a corresponding file named `User1.env`, `User2.env`, etc.

**Example `User1.env`**:

```env
EG_EMAIL=user1@example.com
EG_PASSWORD=YourPasswordHere
EG_OTPKEY=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA

GOG_EMAIL=user1@outlook.com
GOG_PASSWORD=AnotherPasswordHere
```

---

## 🧾 6. Create `fgc.bat` Script

Create the file `%userprofile%\Documents\Git\FGC\fgc.bat` with the following content:

> 💡 This is the final, production-ready version:

```bat
@echo off
echo 👾 This is a helper batch script for Windows for running Vogler's free-games-claimer
echo 👾 For details see: https://github.com/vogler/free-games-claimer/wiki/%5BHowTo%5D-Schedule-runs-on-Windows
echo 👾 Script written by GitHub user nett00n: https://github.com/nett00n

:: -----------------------------------------------------------------------------
:: Set defaults BEFORE attempting to load GLOBAL_VARIABLES.env

set SHOW=1
set TIMEOUT=360
set GIT_BRANCH=main

echo 🔷 Default Variables:
echo ◻ SHOW=%SHOW% (0 = silent, 1 = show browser)
echo ◻ TIMEOUT=%TIMEOUT% seconds between users
echo ◻ GIT_BRANCH=%GIT_BRANCH% repository branch

:: -----------------------------------------------------------------------------
:: Load GLOBAL_VARIABLES.env (REQUIRED)
if not exist "GLOBAL_VARIABLES.env" (
    echo 🟥 GLOBAL_VARIABLES.env not found! This file is required. Exiting...
    echo.
    echo ℹ️  Please create a file named GLOBAL_VARIABLES.env in this directory with at least:
    echo     USERS_LIST=yourUsername1 yourUsername2
    echo.
    TIMEOUT 60
    exit /b 1
)

echo 🔷 Loading GLOBAL_VARIABLES.env...
for /f "usebackq tokens=1,* delims==" %%A in ("GLOBAL_VARIABLES.env") do (
    echo %%A | findstr "^[#]" >nul
    if errorlevel 1 (
        set "%%A=%%B"
        echo ⚙️  Loaded: %%A=%%B
    )
)

:: -----------------------------------------------------------------------------
:: Verify USERS_LIST is set and not empty
if not defined USERS_LIST (
    echo 🟥 USERS_LIST is not defined or empty in GLOBAL_VARIABLES.env! Exiting...
    exit /b 1
)

echo ◻ USERS_LIST = [%USERS_LIST%]

:: -----------------------------------------------------------------------------
:: Check for required tools

echo 🔷 Checking if everything is installed...

where node >nul 2>nul
if errorlevel 1 (
    echo 🟥 Node.js is not installed. Exiting...
    exit /b
)

where npx >nul 2>nul
if errorlevel 1 (
    echo 🟥 npx is not installed. Exiting...
    exit /b
)

echo ✅ All required tools are installed.

:: -----------------------------------------------------------------------------
:: Update Git repository

echo 🔷 Updating Git repository...
cd /d "%userprofile%\Documents\Git\FGC\free-games-claimer" || (
    echo 🟥 Failed to switch to repo directory. Exiting...
    exit /b
)

git checkout .
git checkout %GIT_BRANCH%
git pull

:: -----------------------------------------------------------------------------
:: Install Node.js dependencies and Playwright

echo 🔷 Installing Node.js dependencies...
cmd.exe /c npm install package.json

echo 🔷 Installing Playwright...
cmd.exe /c npx playwright install

cd /d "%userprofile%\Documents\Git\FGC" || (
    echo 🟥 Failed to switch to base directory. Exiting...
    exit /b
)

:: -----------------------------------------------------------------------------
:: Loop through each user
for %%U in (%USERS_LIST%) do call :claim %%U

goto :eof

:: -----------------------------------------------------------------------------
:claim
setlocal
set USER=%1
echo.
echo 🔷 Claiming games for user: %USER%

if not exist "%USER%.env" (
    echo 🟥 %USER%.env not found. Skipping user: %USER%
    goto :eof
)

echo ◻ Loading %USER%.env...
for /f "usebackq tokens=1,* delims==" %%A in ("%USER%.env") do (
    echo %%A | findstr "^[#]" >nul
    if errorlevel 1 (
        set "%%A=%%B"
        echo ⚙️  Loaded: %%A=%%B
    )
)

:: Set browser directory default if not provided
if not defined BROWSER_DIR (
    set "BROWSER_DIR=data/%USER%"
    echo ⚙️  BROWSER_DIR defaulted to: %BROWSER_DIR%
)

:: Claim Epic Games
echo 🔷 Claiming Epic Games for %USER%...
cmd.exe /c node free-games-claimer/epic-games.js

:: Claim GOG
echo 🔷 Claiming GOG games for %USER%...
cmd.exe /c node free-games-claimer/gog

echo 🔷 Waiting %TIMEOUT% seconds before next user...
timeout %TIMEOUT%

endlocal
goto :eof
```

---

## 🗓️ 7. Automate with Task Scheduler

1. Press `🪟 Start`, search **Task Scheduler**.

2. Click **Create Basic Task...**

3. Configure:

   * **Name**: `_Free-Games-Claimer`
   * **Trigger**: `Daily`
   * **Start time**: e.g., `05:00:00`
   * **Action**: `Start a Program`
   * **Program/script**:

     ```
     %userprofile%\Documents\Git\FGC\fgc.bat
     ```

4. Click **Finish**, then **right-click → Run** to test it.
