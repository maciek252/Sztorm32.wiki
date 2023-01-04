### Sztorm32-Lite

This is a simplified version of the project, not changing the internal WG2X implementation of the gimbal part, but taking over the control.

The project aims to provide a dedicated firmware for ESP32 Vroom. At the current stage, it is possible to receive the gimbal status and issue commands by an USB-TTL interface, soldered as explained in the following photo:

[[https://github.com/maciek252/Sztorm32/blob/main/photo/WG2Xboard.jpg]]

after connecting the interface and selecting the baudrate of 115200, the python script Sztorm32-Lite/pyserial1.py can be used for issuing commands, and the telemetry from the gimbal will be received.

