## The hardware

In the original hardware the MCUs are GD32 (a clone of STM32F103). Quart resonators on every board are running at 12 MHz.

### The motherboard (yaw axis)

The motherboard (and the control of the yaw axis) contains also some stuff for charging the lipo battery. It also has an ESP32 chip for controlling the wifi and bluetooth communication.

The connections with the MCU are (pin labels for STM32F103):

- Serial2 to the ESP32 (PA2, PA3)
- Serial3 to the roll module (PB10, PB11)
- Serial1: PB6, PB7 connected to the USB socket. Note that it does not connected to the DM pins (PA11, PA12)
- MQ730 magnetic encoder: SPI1 (PA6: MISO, PA7: MOSI, PA5: SCK), PA1 as the chip select (CS)
- AM2827 motor controller: 3-PWM for controlling the phases, 3PWMs for disabling the stand-by (high impedance) for every phase, PA8, PA9, PA10 for PWMs, PB13, PB14, PB15 for complementary PWMs enabling the driver
- current sensors: two resistor sensors + an operational amplifier, the MCU pins PA0 and PA4


### the pitch board


- MQ730 magnetic encoder: SPI1 (PA6: MISO, PA7: MOSI, PA5: SCK), PA1 as the chip select (CS)
- AM2827 motor controller: 3-PWM for controlling the phases, 3PWMs for disabling the stand-by (high impedance) for every phase, PA8, PA9, PA10 for PWMs, PB13, PB14, PB15 for complementary PWMs enabling the driver
- current sensors: two resistor sensors + an operational amplifier, the MCU pins PA0 and PA4
- IMU: MPU6500
    SDO -> PB4
    SDA/SDI -> PB5
    SCL/SCK -> PB3
    CS -> PB8
- Serial - 