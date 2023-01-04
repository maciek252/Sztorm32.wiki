### the development plan

- investigating the circuitry (mostly done)
- checking if the MCUs can be replaced (confirmed)
- setting up the customized Chibios program (done)
- enabling the serial ports (done)
- enabling SPI for the magnetic encoder (done)
- enabling the timers to run the motor driver chip (done)
- adding a simple non-FOC block motor driver software
- enabling the ADC converters for the current sensors
- adding a FOC-based motor driver software, using the encoder and current sensors
- enabling the IMU on the motherboard
- enabling the roll and pitch boards
- enabling the SPI-based IMU connected to the pitch board
- implementing the NT bus protocol for the serial links between the modules
- implementing the gimbal algorithm

- checking how to flash the firmware onto ESP32, if this component is write protected and needs to be replaced
- restructuring the code to allow for different MCU types and all the modules

