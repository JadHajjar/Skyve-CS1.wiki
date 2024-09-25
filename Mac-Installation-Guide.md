# Skyve - macOS Installation Guide

**__Follow These Instructions to Install Skyve:__**

1. Open Terminal  
   **IMPORTANT - you must press Return (enter key) after pasting each line of code into the terminal.**

2. Copy and paste this line of code into Terminal:  
   `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

3. Next, copy and paste this line of code into Terminal:  
   `brew install --cask --no-quarantine wine-devel`

**3.1 -> getting an error after step 3? Copy and paste this line of code into Terminal:**  
   `brew tap homebrew/cask-versions`

**3.2 -> Then, copy and paste this line of code into Terminal:**  
   `brew install homebrew/cask-versions/wine-devel`

4. Then, copy and paste this line of code into Terminal:  
   `brew install winetricks`

5. After download and installation is complete, copy and paste this into Terminal:  
   `WINE=wine64 winetricks settings fontsmooth-rgb mackeyremap=both`

6. Open Cities: Skylines as normal.

7. Go to the Content Manager, search for, and enable Skyve.

8. Once enabled, a button will appear that says "**SKYVE**." Click this, and a Finder window will open with the Skyve.exe file inside. Double-click to open.

---

**__Having Issues?__**

Skyve.exe might not open with WINE automatically. Right-click on it, hover over "**Open With**" and click "**Other...**" and select Wine Devel from the list of applications.

The first time you attempt to run Skyve, macOS security features will likely block the application from running. To fix this, do the following:

**On macOS Ventura (13.0) or later:**  
Go to System Settings -> Privacy & Security -> scroll down and click “Open Anyway.”

**On macOS Monterey (12.6.5) or earlier:**  
Go to System Preferences -> Security & Privacy -> and click “Open Anyway.”

---

**__Still Having Issues?__**

Get help and support on [T.D.W.'s Village](https://steamcommunity.com/linkfilter/?url=https://discord.gg/E4k8ZEtRxd) Discord server.

---

**__Context - What Am I Installing?__**

In order for Skyve to work on macOS, we're using [WINE](https://dl.winehq.org), a compatibility layer software that allows macOS and Linux users to run Windows applications (.exe files) without having to install a Windows operating system (step 3).

In order to install WINE correctly, we're using [Homebrew](https://brew.sh), a command-line package manager for macOS and Linux that makes it easier to install the software (step 2).

After installing WINE, the commands in steps 4 and 5 enable font smoothing and macOS key mapping for an optimal user experience.

*Updated: May 25, 2023*
