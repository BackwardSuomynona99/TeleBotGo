# TeleBotGo


---

## Current Features

- GUI Builder
- Anti-Kill: Terminating TeleBotGo will BSOD Computer
- Mutex (single instance)
- Antivirus Evasion:
  - Excludes current drive from Windows Defender
  - Lifetime AMSI and ETW patch
- Overtakes Hosts File
- Anti-Analysis for VMWare, VirtualBox, Sandboxes, Emulators, Debuggers, Any.run, Tria.ge
- Advanced AntiDebug
- Extracts WiFi Passwords
- Persistence:
  - Task Scheduler if Admin
  - Registry key if not Admin
- Backup Codes for Discord, Epic Games, Github
- Discord Token grabber for Discord PTB, Discord, Lightcord, Discord Canary
- Browsers:
  - Steals logins, cookies, credit cards, history, and download lists from 37 Chromium-based browsers
  - Steals logins, cookies, history, and download lists from 10 Gecko browsers
- Spreading: Executes and spreads specified message through Discord
- Disables TaskManager
- Disables Factory Reset
- Fake Error
- File Pumper
- Launches site
- Hides Console Window
- Swaps Mouse Buttons
- Changes Wallpaper
- Text-to-speech upon execution
- System Info

## Installation & Setup
### Pre-requisites:
- [The Go Programming Language](https://go.dev)
- [GCC/MinGW-w64](https://www.mingw-w64.org/)
- For help on installing MinGW-w64, consult [this link](https://code.visualstudio.com/docs/cpp/config-mingw).

### Building
- If you are building from source, you must run the following commands in your terminal.
- ```set CGO=1```
- ```go run main_gui.go```
- This command might take a few minutes as Go has to install packages such as Fyne, which are quite large.
- Once it finishes building, you will be presented with the builder UI and you will be able to proceed.

### Creating a Telegram Bot
- As this stealer uses Telegram for delivery of logs, you are required to create a bot.
- The first thing you must do is message [BotFather](https://t.me/botfather) and create a new bot.
- Once you have the bot created, message [chatIDrobot](https://t.me/chatIDrobot) to receive your chat ID.
- You can then put both of these values in the builder.
- Don't forget to start a conversation with the bot you just created, as you won't be able to receive messages otherwise.

---

## FUTURE IDEAS FOR US
- Refracture Code (its messy)
- Games Stealing (Riot,Epic,Steam stealing)
- Self Destruct (Melt file)
- Kill Discord Token Protector
- Modify Assembly Info (Icon,Assm Info etc) (metadata)
- Documentation inside GUI, what each thing does.
- check if user is running on server ```http://ip-api.com/line/?fields=hosting```
- after check if it has stimulated a fake https con or not


