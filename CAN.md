![CANpic](https://github.com/WilliamLim781/PCB_practice/assets/113472670/c90e9a56-8800-4800-8d47-a7dab38eb05e)

# structure
Since I've chosen to use a built-in CAN controller in the MCU the basic structure consists of just the MCU and a CAN transceiver.

# parts
previous iterations used the TJA 1050 but that is currently deprecated. This means that newer designs are using the TJA 1051 CAN transceiver. The only large difference between the TJA 1050 and the TJA 1051 is really just the CAN silent mode pin addition. All this really does is set the TJA 1051 into sleep mode to reduce the current draw.

# wiring
### CAN+ and CAN-
CAN + and CAN - will be hooking up to a terminal since this is the CAN bus and needs to be connected to the CAN bus. also the use of a 120 ohm resistor is used as a termination resistor. If termination is not wanted the use of a jumper could give the user and option if they want to terminate the CAN bus.
### TX and RX
The TX and RX pins are connected to the TX and RX pins of the CAN controller that is located on the MCU itself.

### CAN silent mode
this is just connected to any GPIO pin on the MCU or any type of switch. High turns on CAN silent mode and Low turn off the CAN silent mode. Note that the logic level HIGH for the TJA 1051 is 4.5 - 5.5 ( basically 5V)
 
