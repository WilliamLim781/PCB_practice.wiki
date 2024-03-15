![BOOT0](https://github.com/WilliamLim781/PCB_practice/assets/113472670/d2898be5-6af3-4c1a-95da-591839de78a5)
# logic

<img width="732" alt="Boot0" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/cbc8127c-b29f-418d-aabe-a714eb19b951">
The picture just shows the logic of Boot0. Most of my designs do not contain a BOOT1 pin so you consider BOOT1 = 0. Flash if the code that is flashed to the MCU and System memory is the built-in code in the MCU. Also the system memory is just the bootloader of the MCU.

# pcb

This is the basic iteration of how to wire a BOOT0 circuit. the use of an SPDT switch to select between GND and 3.3V to select either flash or bootloader. When you select the 3.3 V you select the bootloader built-in the MCU and run the built-in program. When you select GND you select the custom program that you flash to the MCU.

# Note

Boot0 can pretty much be bypassed if the board is programmed via SWD. This means that the state of Boot0 doesn't really matter if you want to program SWD. This means if SWD is the main form of programming, Boot0 can permanently be tied to the ground (main flash memory).