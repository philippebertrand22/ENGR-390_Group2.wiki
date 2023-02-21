Welcome to the ENGR-390_Group2 wiki!


## Getting ESP32 to work on your computer
   

 ESP32 comes from a Chinesse company called Espressif

**1. Install drivers just so that your computer recognizes the ESP32.**

One of my computer already had the working driver. Found in device manager/ports/Silicon Labs CP210x...

On another had to do device manager/right click on the device that wasn't recognized/update driver and manually direct it to the files I downloaded:
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

**2. Install git:**

https://git-scm.com/downloads

**3. In VScode install the following extensions:**

* Github Pull Requests and Issues
* Python (if you do Terminal/New Terminal and write python, should get something.
* C/C++ Once you do that, make sure to follow all of these steps: https://code.visualstudio.com/docs/cpp/config-mingw
* PlatformIO

I still had to install python from the microsoft store. Worked after that


**4. Follow this guide to get a basic blink example to work.**

**Start a new project**
* Click the PlatformIO button on left (alien thingy)
* + New Project
* Espressif ESP32 Dev Module

* The code is in src/main
* To build and upload, its the right arrow at the bottom of the screen in blue bar.
* When uploading to board, you have to hold down the "Boot" button for about 2 secs when it gets to the "Connecting..." part
