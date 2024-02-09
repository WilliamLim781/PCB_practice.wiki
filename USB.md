# Basic
USB( Universal Serial Bus) is a standard protocol for information transfer among different devices. As the name suggests, USB is a serial Bus, meaning data is sent sequentially. Unlike other Serial communications like I2C and SPI, USB is an asynchronous protocol that doesn't require any clock. Data is sent via differential pairs, meaning two different wires are responsible for data transmission. In addition to the differential pair a USB connector will also contain a Vbus pin for power and a ground pin. 

<p align = "center">
<img width="543" alt="usb" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/4c615435-66c1-4111-84b7-3ae5000cc787">
</p>

The USB will also contain a shield pin for EMI suppression and if the USB is an OTG device, then it will also contain an ID pin. 


# STM32 implementation for data transfer

STM32CubeIDE provides a HAL for USB and a FATfs for the middleware for storing data. For data transfer, the USB will act like a host and connect to a peripheral device(External storage device). ST provides a general schematic design to use the USB for peripheral connection and can be seen below

<img width="745" alt="usb" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/da4b8b8b-da24-4f87-8ff9-564312157654">

NOTE: DP and DM are the differential pair for the USB and have to be routed as a differential pair. For USB, the differential impedance is 90 ohms with a tolerance of 10 % 

Something to note when looking at the schematic you can see that Vbus is powering the stm32 microcontroller but since Vbus is standardized to 5V a regulator of some sort is needed to convert 5v to Vdd(typically 3.3V). Also, something else to note is that the schematic doesn't show any filtering for the Vbus to the Vdd source. There will typically be decoupling capacitors on the Vdd to filter the supply voltage to make it more stable.

# improvements
![usb](https://github.com/WilliamLim781/PCB_practice/assets/113472670/806d8b15-b02e-4a70-827d-90472f3bef88)

This particular version adds over current protection. Which would be a USB standard. Which is something that should be considered in the future. This particular setup is for USB host devices and for upstream data. Other general applications can be seen in the application note of the STM32 notes 

# Sources
RM0090 Rev 19 a reference manual for the stm32f429 boards written by ST
https://www.st.com/resource/en/application_note/an4879-introduction-to-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf
