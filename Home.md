The aim of the project is to provide the open source software for the wearable GoPro-size gimbals, targeting at excellent and cheap FeyiuTech WG2/WG2X models. The main area of application is the UAV domain, with mavlink capabilities. The ultimate target is to get as close as possible to the STorM32 project, taking advantage of the modern hardware.

Right now, the [Sztorm32-lite](https://github.com/maciek252/Sztorm32/wiki/Sztorm32-lite) subproject is being actively developed, replacing the original code in the gimbal's ESP32 controller which provides the high-level control of the gimbal logic. The low-level part (composed of three STM32F103 controllers) is not changed. The original gimbal control loops are not modified. As ESP32 has no read/write control/fuse of any kind, the factory-provided firmware can be downloaded and uploaded later, bringing the gimbal back to the factory state.

In the future, [Sztorm32](https://github.com/maciek252/Sztorm32/wiki/Sztorm32) - the complete analog of STorM32 is planned to be developed, implementing also the control of the gimbal controller control loops. Replacing the STM32 on every of the gimbal PCBs will be necessary, in order to make them flashable and also take advantage of newer, more advanced ARM development lines while preserving the pin compatibility.


