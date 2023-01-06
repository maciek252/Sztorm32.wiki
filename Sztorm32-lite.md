This is a simplified version of the project, not changing the internal WG2X implementation of the gimbal part, but taking over the control over gimbal. It will be capable of setting the gimbal angles, running scripts, receiving mavlink, providing telemetry, etc. It provides a dedicated firmware for ESP32 Wroom being the part of the gimbal motherboard (the yaw module as called in STorM32). 

Unfortunately, the [gimbal internal communication protocol](https://github.com/maciek252/Sztorm32/wiki/Communication-protocol-between-ESP32-and-STM32) seems not to provide commands for changing the gimbal position according to some absolute or relative frame of reference. However, as this project shows, this key feature can be implemented by the algorithm providing input to the virtual joystick controlling gimbal movements, as it is available in the Android Feyiu-ON app. This plus the information about the gimbal position makes it possible to simulate the missing function.



# Configuring the build environment and the IDE

The test program has been created in the Arduino environment for ESP32. The following steps have been needed in order to build it:

1. Download and install the ESP-IDF environment

https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html

2. Download and install an Eclipse IDE
3. Choose the Sloeber Arduino extension from the Software Market and install it
4. Add the esp32 entry to the list (the last position), and restart.

<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber1.png" width=30% height=30% ></p>

5. Add -fpermissive parameter in order to get rid of compilation errors:
<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber2.png" width=30% height=30% ></p>

6. Set the board parameters:

<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber3.png" width=30% height=30% ></p>

7. And now import the project and it should get built fine:
<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber4.png" width=30% height=30% ></p>


# Flashing the ESP32

In order to open the gimbal case, pry the rubber pads on the bottom. Under them, there are 4 hex screws which need to be removed. That's all.

It is necessary to solder the following cables to ESP32:

<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/WG2X_flashESP32.jpg" width=30% height=30% ></p>

* GND - to any GND soldering pad, I've used the STM32's SWD port
* EN - pin 9
* TX - pin 41
* RX - pin 40
* CLK - pin 23

<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/esp32-pinout-chip-ESP-WROOM-32.webp" width=70%  ></p>

Then, entering into the ESP32 is somehow similar to STM32 as used in STorM32:

1.   Connect the GND, RX and TX wires to the USB-TTL adapter board. 
2.   Connect CLK and EN wires to GND
3.   Disconnect from GND first EN and then CLK 
4.   Now ESP should be in the bootloader mode, what can be confirmed by issuing the esptool chip_id from a linux console. The answer with the chip id and parameters should be returned.

# Downloading the original Feyiutech image

It is possible (I've verified this many times) to reflash back the original image to ESP32, and then the gimbal works as if nothing has been modified. 

* Downloading the image from ESP32 to disk (newer ESP-IDF versions also work):

python esp-idf-v4.4.2/components/esptool_py/esptool/esptool.py -b 115200 read_flash 0 0x400000 flash_dump.bin

* Uploading to ESP32:

python ~/d/esp-idf/esp-idf-v4.4.2/components/esptool_py/esptool/esptool.py -b 115200 write_flash -z 0x400000 flash_dump.bin

# Listening to original protocol and issuing commands from a PC

I've used this setup for issuing the commands from a laptop (without reflashing the ESP32) and listening the gimbal answers. It's not needed for flashing nor running the Sztorm32-lite project.

[[https://github.com/maciek252/Sztorm32/blob/main/photo/WG2Xboard.jpg]]

after connecting the interface and selecting the baudrate of 115200, the python script Sztorm32-Lite/pyserial1.py can be used for issuing commands, and the telemetry from the gimbal will be received.

