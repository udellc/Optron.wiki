# Welcome to the Arduino IDE SET-UP GUIDE
Download and install the latest version of the Arduino IDE
### NOTE: If installing on Linux see the official Linux install guide
* Start the IDE and navigate to File->Preferences (Windows/Linux), Arduino->Preferences (MacOS/OSX)
* Find "Additional Boards Manager URLs" dialog box and copy/paste the following url:
* https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
* Click OK and restart the IDE

### Follow Adafruit's instructions on how to:
* Install M4 board support for
  * Arduino SAMD Boards (32-bits ARM Cortex-M4+)
  * Adafruit SAMD Boards
* Install boards short instructions:
  * Open the Board Manager by navigating to Tools->Board->'Boards Manager'
  * Install Arduino SAMD Boards Support (version 1.6.11 or later), by typing Arduino SAMD in the top search bar. Click install on the entry named "Arduino SAMD Boards (32-bits ARM Cortex-M4)
  * Install Adafruit SAMD Package to add board file definitions. Type Adafruit SAMD or feather in the top search bar. Click install on the entry named "Adafruit SAMD Boards". The description of the package should mention support for feather M4 Itsy Bitsy
  * Close the board's manager and restart the IDE
  * Navigate to Tools->Board, the Adafruit Feather M4 boards should be listed, select Adafruit Feather M4 Itsy Bitsy
  * Install drivers if on Windows 7


## Select Board
### Set your Board Profile to the Adafruit ItsyBitsy M4 (SAMD51)
Select: Tools > Board > Adafruit ItsyBitsy M4 (SAMD51)
### Turn on Verbose output for Upload
* PC: File > Preferences
* Mac: Arduino > Preferences
* Show Verbose output during: [check the upload box only]
* Plug in your Feather M4 Board
### Connect a USB Micro Cable between your Feather M4 and computer USB port, then select your device via:
* PC: Select: Tools > Port > COMx
* Mac: Select: Tools > Port > Feather M4 Itsy Bitsy


## Objective #2
Let more people engage broader communities in performing and experiencing music through movement and light

## Outcomes
![](https://www.flickr.com/photos/185091197@N05/48938806767/in/dateposted-public/)

## Future
Update Optron PCB to have 2 Vibration motor ports, 5VDC Optimize guitar neck Water-proof enclosure design Make guitar body host protected electronics

## Resource List
https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki https://docs.google.com/spreadsheets/d/1HyZ5SBtRqZCc-czrrO3Rv7OE1qSAPA4sA5xyrVpENjw/edit#gid=0