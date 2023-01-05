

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

001005 ff00000000 - start sending telemetry (gimbal status)

001005 0000000000 - stop sending TM

001105 00FF000000 - joystick move yaw right (clockwise) 
FF is the force applied, between FF and 00

001105 9000FF0000 - joystick move yaw left (anticlockwise)

001105 90000000FF - joystick move pitch down
001105 900000FF00 - joystick move pitch up

(with joystick the balance of the contradictive directions is taken, for example xxxxxxFFFF makes no pitch move)

020D03 23F100 - adjust the horizon 

setting the motor strength 

A5 5A 02 0D 03 07 VAL1 VAL2

07, 08, 09 - yaw, roll, pitch (to verify the order)

#### the gimbal's STM32F103 -> ESP32 (gimbal status)

a telemetry frame:

A5 5A 03 10 08 01 

A3 35 - pitch pos

C8 02 - roll pos

F5 BB B8 - yaw pos

CRC1 CRC2

# setting configuration parameters on the gimbal:

02 0d 03 PARAMETER_CODE VALUE1 VALUE2 (the number of values can be different)

The PARAMETER_CODE can be (not all possibilities covered yet):

*	ReversePanningControlBool = 0x0A,
*	ReverseTiltingControlBool = 0x0B,
*	TiltingSpeed = 0x0C,
*	PanningSpeed = 0x0D,
*	MotorStrengthTiltAxis = 0x07,
*	MotorStrengthPanAxis = 0x09,
*	MotorStrengthRollAxis = 0x08,
*	Scene = 0x12,
*	TimelapsePanningSpeed = 0x14,
*	TimelapseTiltingSpeed = 0x15,
*	HorizontalCalibration = 0x16
