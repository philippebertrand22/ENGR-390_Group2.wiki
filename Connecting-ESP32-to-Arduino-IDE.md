### If your computer does not recognize it when you plug it in

**Install drivers so that your computer recognizes the ESP32.**

One of my computer already had the working driver. Found in device manager/ports/Silicon Labs CP210x...

On another had to do device manager/right click on the device that wasn't recognized/update driver and manually direct it to the files I downloaded:
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

### In Arduino IDE
* File / Preferences
* Additional boards manager URL

And add
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

* Go to Tools > Board > Boards Manager
* Search **esp32**
* Install **esp32 by Espressif Systems**
* Go to Tools > Board > esp32 > **ESP32-WROOM-DA Module**

### Libraries

1. Tools > Manage Libraries
2. Search & install **sparkfun LSM9DS1**
3. Search & install **TinyGPSPlus**
4. Search & install **EspSoftwareSerial**
5. Search & install **ESP32_Pinoo**
6. Search & install **firebase arduino client library esp32**
7. Search & install **PulseSensor**



