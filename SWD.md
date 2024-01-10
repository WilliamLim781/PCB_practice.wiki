# fundamentals
SWD( Serial Wire Debug ) is a 2-pin ( sometimes 3) connection that allows you to debug and program an ARM-based microcontroller. 
The ARM website states that the specifications for SWD to be 
- Voltage range: 1.2 V .. 5.5 V
- Clock speed: configurable up to 10 MHz
- SWO trace capturing: data rate up to 50 Mbit/s (UART/NRZ Mode)
- Isolation: 1 kV
- Supports hot-plugging to a running target

The ARM website also states that the main difference between JTAG and SWD is "The Serial Wire mode differs to JTAG debugging, because only two pins are used for the communication. A third pin can be used optionally to trace data. JTAG pins and SW pins are shared."

which leads to the pinout of SWD 
 - SWDIO -> Data I/O pin -- Use 100K Ohm pull-up resistor to VCC.
 - SWO   -> Optional trace output pin.
 - SWCLK -> Clock pin -- Use 100K Ohm pull-down resistor to GND.
 - VCC   -> Positive Supply Voltage -- Power supply for JTAG interface drivers.
 - GND   -> Digital ground.
 - RESET -> RSTIN/ pin -- Connect this pin to the (active low) reset input of the target CPU.

SWD connectors follow a similar pinout to JTAG just which means that the same connector can be either a JTAG or SWD connector

![swd connector](https://github.com/WilliamLim781/PCB_practice/assets/113472670/73afd804-bc33-4f14-9fe6-5423bb3b2ff2)

NOTE: key has no purpose as it is supposed to serve as a "key" to properly orient the connector.
# schematic
luckily ARM provides a schematic that you could follow to help incorporate a JTAG/SWD connector to your schematics

![shcematic](https://github.com/WilliamLim781/PCB_practice/assets/113472670/3602e44a-6ee8-46d5-bb7c-fb09389d280d)


# resources 
https://developer.arm.com/documentation/101636/0100/Debug-and-Trace/JTAG-SWD-Interface