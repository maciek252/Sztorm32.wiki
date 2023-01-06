

In the original hardware the MCUs are GD32 (a clone of STM32F103). Quart resonators on every board are running at 12 MHz.

# The motherboard (yaw axis)

The motherboard (and the control of the yaw axis) contains also some stuff for charging the lipo battery. It also has an ESP32 chip for controlling the wifi and bluetooth communication.

The connections with the MCU are (pin labels for STM32F103):

- Serial2 to the ESP32 (PA2, PA3)
- Serial3 to the roll module (PB10, PB11)
- Serial1: PB6, PB7 connected to the USB socket. Note that it does not connected to the DM pins (PA11, PA12)
- MQ730 magnetic encoder: SPI1 (PA6: MISO, PA7: MOSI, PA5: SCK), PA1 as the chip select (CS)
- AM2827 motor controller: 3-PWM for controlling the phases, 3PWMs for disabling the stand-by (high impedance) for every phase, PA8, PA9, PA10 for PWMs, PB13, PB14, PB15 for complementary PWMs enabling the driver
- current sensors: two resistor sensors + an operational amplifier, the MCU pins PA0 and PA4

ESP32 pins:

- 33 powered if an USB cable is connected
- 16 something with power, unclear yet
- 18 main power button
- 19 power off

- 27 green front led 
- 14 red front led
- 32 blue front led
- 23 green side led
- 25 red side led
- 12 blue side led ?

- 16 serial RX to STM32
- 17 serial TX to STM32

- 26 left function button

- 34 battery voltage

## Reading the battery voltage

Readings of analog input from the 34 pin, with the hours. The gimbal was switched on and initially disconnected from the USB:

-  15:12 1453
-  16:49 1350
-  17:51 1322
-  19:07 1254
-  19:16 1251
-  19:45 1231
-  19:47 1261 (reconnecting USB)
-  20:03 1314
-  23:38 1510


## LEDs

There are two multi-colored LEDs on the main board. They are controlled by the ESP32.

## USB socket

Connected to STM32.

# the pitch board


- MQ730 magnetic encoder: SPI1 (PA6: MISO, PA7: MOSI, PA5: SCK), PA1 as the chip select (CS)
- AM2827 motor controller: 3-PWM for controlling the phases, 3PWMs for disabling the stand-by (high impedance) for every phase, PA8, PA9, PA10 for PWMs, PB13, PB14, PB15 for complementary PWMs enabling the driver
- current sensors: two resistor sensors + an operational amplifier, the MCU pins PA0 and PA4
- IMU: MPU6500
    SDO -> PB4
    SDA/SDI -> PB5
    SCL/SCK -> PB3
    CS -> PB8
- Serial - 


# inter-module connections pinout

- Yaw - Roll:    TX RX GND GND +3.3V +3.3V +VBAT +VBAT
- Roll - Pitch   TX RX GND GND +3.3V +VBAT
- Pitch - IMU    it's SPI + 3.3V + GND

# Differences between WG2 and WG2X

* WG2X has yaw-roll arm bent at a not-right angle, so that the camera can be accessed without being removed from the gimbal

* WG2 is more water-proof than WG2X (IP66 vs splashproof). All the WG2's printed circuits are protected with a waterproof films and are very thin, which makes soldering (not to mention replacing chips) very difficult. On the contrary, the WG2X boards are very good for soldering, and replacing elements is not a problem at all.