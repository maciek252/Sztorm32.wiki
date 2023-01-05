

### The WG2X protocol between the "motherboard" and the VROOM ESP32

baudrate: 115200

The general format of a frame (in both directions):

(an example frame)

**A5 5A** 02 0D 03 0D 64 00 **59 B4**

* **A5 5A** - the start marker
* 02 0D - the id (maybe it has some structure)
* 03 - number of the argument bytes
* 0D 64 00 - the arguments
* **59 B4** - the CRC16-XMODEM checksum (without the start marker)


#### ESP32->the gimbal's STM32F103

* 001005 ff00000000 - start sending telemetry (gimbal status)

* 001005 0000000000 - stop sending TM

* 001105 00FF000000 - joystick move yaw right (clockwise) 
FF is the force applied, between FF and 00

* 001105 9000FF0000 - joystick move yaw left (anticlockwise)

* 001105 90000000FF - joystick move pitch down
* 001105 900000FF00 - joystick move pitch up

(with joystick the balance of the contradictive directions is taken, for example xxxxxxFFFF makes no pitch move)

* 02 40 02 05 02 - recenter the gimbal

* 02 0f 00 - reset the gimbal (what exactly does it mean?)

#### the gimbal's STM32F103 -> ESP32 (gimbal status)

a telemetry frame:

* **A5 5A** 03 10 08 01 A3 35 (pitch pos) C8 02 (roll pos) F5 BB B8 (yaw pos) **CRC1 CRC2**



# setting configuration parameters on the gimbal:

02 0d 03 PARAMETER_CODE VALUE1 VALUE2 (the number of values can be different)

The PARAMETER_CODE can be (not all possibilities covered yet):

*	ReversePanningControlBool = 0x0A, values 00 00 or 01 00
*	ReverseTiltingControlBool = 0x0B,
*	TiltingSpeed = 0x0C,
*	PanningSpeed = 0x0D,
*	MotorStrengthTiltAxis = 0x07, values 00 00 up to 64 00
*	MotorStrengthPanAxis = 0x09, values 00 00 up to 64 00
*	MotorStrengthRollAxis = 0x08, values 00 00 up to 64 00
*	Scene = 0x12,
*	TimelapsePanningSpeed = 0x14,
*	TimelapseTiltingSpeed = 0x15,
*	HorizontalCalibration = 0x16

# getting a configuration parameters from the gimbal:

* 02 0e 01 PARAMETER_CODE

The answer depends on how the given parameter is represented (by how many bytes). 
For example for the timelapse tilting speed the answer will be:

* 03 0E 04 15 00 57 02 

where 0x15 encodes the parameter id and the remaining bytes encode the values.



