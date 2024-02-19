![applicationOfLsm6dsox](https://github.com/WilliamLim781/PCB_practice/assets/113472670/bfaadff0-9faa-416e-a373-f4f4827ef387)


# Modes
The LSM6DSO contains different modes at which you can connect to which you can connect the board. Each mode has different applications and requires different wiring of the chip. The picture above provides different scenarios in which you would use the modes provided for the LSM6DSO.

# Mode 1 
Mode 1 seems to be sufficient for what I want to use the LSM6DSO So for that mode a sample wiring schematic is also provided to have the functionality of mode 1. 

![lsm6dsoxPCBNotes](https://github.com/WilliamLim781/PCB_practice/assets/113472670/a464a288-80c2-4798-9213-638e8e0a8453)

# SDO/SAO
this pin is a physical pin that can be used in the I2C configuration to change the address of the sensor

![SDO](https://github.com/WilliamLim781/PCB_practice/assets/113472670/f1df68d2-6a17-4e30-a7d0-8a14a904ac19)
for SPI the SDO pin just becomes the slave data out pin (MISO)


# Resources

https://www.st.com/resource/en/datasheet/lsm6dso.pdf