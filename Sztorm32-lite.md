This is a simplified version of the project, not changing the internal WG2X implementation of the gimbal part, but taking over the control.

The project aims to provide a dedicated firmware for ESP32 Vroom. 

# Configuring the build environment and the IDE

The test program has been created in the Arduino environment for ESP32. The following steps have been needed in order to build it:

1. Download and install an Eclipse IDE
2. Choose the Sloeber Arduino extension from the Software Market and install it
3. Add the esp32 entry to the list (the last position), and restart.

<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber1.png" width=30% height=30% ></p>

4. Add -fpermissive parameter in order to get rid of compilation errors:
<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber2.png" width=30% height=30% ></p>

5. Set the board parameters:

<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber3.png" width=30% height=30% ></p>

6. And now import the project and it should build:
<p style="text-align:center;"><img src="https://github.com/maciek252/Sztorm32/blob/main/photo/Sloeber4.png" width=30% height=30% ></p>


# Flashing the ESP32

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

# Listening to original protocol and issuing commands from a PC

[[https://github.com/maciek252/Sztorm32/blob/main/photo/WG2Xboard.jpg]]

after connecting the interface and selecting the baudrate of 115200, the python script Sztorm32-Lite/pyserial1.py can be used for issuing commands, and the telemetry from the gimbal will be received.

