1. Download the current version of the [Arduino IDE](https://www.arduino.cc/en/main/software).
2. Install [ESP32 Board Manager](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md) in Arduino IDE's Board Manager.
3. In the Arduino IDE's Library Manager, search for “[TMCStepper](https://github.com/teemuatlut/TMCStepper)” and install the library.
4. Download the [GRBL_ESP32](https://github.com/bdring/Grbl_Esp32) main branch code.
5. Unzip the file.
6. Copy the folders in the Libraries folder into your Arduino IDE library directory.
7. Inside of the GRBL_ESP32 directory, open config.h in Arduino IDE.
    1. Change the CPU map to: CPU_MAP_TMC2130_PEN
    2. Uncomment the COREXY feature to enable it
    3. Save and close config.h
8. Set your "tools" settings in Arduino IDE to the following:

￼![Board flash settings](￼https://imgur.com/a/6SpwJMW)

9. Open Grbl_Esp32 in the IDE and press "Upload code”.
     1. Consult [this page](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware) for troubleshooting.
10. Mount the ESP32 and the drivers onto the board, being careful to note the orientation of the components.
11. Plug in the power supply and find the wifi network GRBL_ESP. Login with pw 12345678.
12. Load the provided GRBL firmware settings file.
13. Plug in the motors and jog the controller to verify the 4-pin connector orientation is correct (needs explanation).
14. Unplug from power, put the board in its case, apply strain relief, and you’re ready to plot!
