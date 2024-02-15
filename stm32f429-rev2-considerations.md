# Size
The first consideration for a second revision is the size of the board. The first revision ended up being somewhere in the ballpark of 6x4 inches. Which isn't necessarily big but having a smaller board will be preferable. So for the second revision shrinking the board will be one of the primary goals. Also just consumer PCB manufacturers charge less for 2-layer boards if it is within the 100x100 mm dimension and for 4-layer boards if it is within the 50x50 mm dimensions. I don't think I can make it within the 50x50mm dimension if the DAQ is one complete board( it may be possible if done in many different boards connected like a hat). Regardless if it's possible it will still be worth a shot in trying.
# USB
![usb](https://github.com/WilliamLim781/PCB_practice/assets/113472670/0c692904-11ce-4098-8209-17e8528e2820)

the first revision didn't include a current limiter power switch for simplicity's sake. This is fine for prototyping a custom stm32 board to see if it works. However, once the prototyping is done, a current limiter power switch shouldn't be ignored.

a possible solution is given by the application note itself saying that you could use their STMPS2151STR or any equivalent switch circuit.

![switch](https://github.com/WilliamLim781/PCB_practice/assets/113472670/29185910-cb67-4e9f-8b47-ca0d45b5d758)

This is the picture of ST's overcurrent switch product. here is a mock idea of how this IC chip could be wired with the over current power switch.
![usbpinouts ](https://github.com/WilliamLim781/PCB_practice/assets/113472670/01c01bf9-8eaf-48c3-9631-bb099253695d)

looking at the ratings for the IC chip it seems that to get a Vout of around 5V you would need to make the input around 5V as well.


![ratings](https://github.com/WilliamLim781/PCB_practice/assets/113472670/d4aaaa8a-647e-4686-b3e7-48f14ea0197d)

Vout seems to be plus or minus vin so vin should probably be around 5v which isn't a big deal since you can just use the output of the voltage regulator instead of 3.3 for vin.

The fault pin is just a logical pin so it would mean that you need to connect this to a GPIO pin and use it to disable the enable GPIO when the fault pins flags. Note that this is an active low pin which means that the logic is reversed compared to normal logic. So a high is a 0 volts and a low is a logic high. I'm not completely sure what is considered a logic high in this case but if I had to guess it would be vin. Note that if it is vin then it would trying to keep vin to 3.3V would be ideal since the logic level in the microcontroller will be 3.3V and I don't think the GPIO pins are 5v tolerant(not 100% sure about this).

finally, since the first prototype was made purely in the mind of testing whether or not a functional schematic could be made, 3 USBs are used rather than 2. For the next iteration combining the PWR USB and the USB to UART USB together would be ideal. I would still rather keep the USB data transfer the same as that should be used to interface with a USB device like a flash drive. 

# connectors

the first revision used Molex mega fit connectors which aren't a bad choice but the problem is that they contribute to the overall size of the board. In order to reduce this size I've considered going with more smaller connectors like a JST connector or a small Mole connector. I still think having 6 pins is a relatively good idea since I haven't had the need to go more than that. Also JST connectors are just cheaper than the Molex connectors too. 

# CAN

there isn't much else to do for this but the addition of a jumper or a switch that allows the user to selectively choose whether or not they want to terminate the CAN bus from here. 

# USB to UART IC

probably should look for how to use the GPIO pins and configure the PCB accordingly.

Also, I'm considering changing the pin headers to screw terminals since they may perform better than pin headers. This is a low-priority thing since I don't think these pins will be used but it would be nice to just have it.

# I2C

looking at the current sensor lineup I don't think there will be a need for the 400 kHz mode so I'm thinking about changing the resistor values to 10 kHz to reduce the current draw from the pull-up resistors.

# 5V to 3.3V converter

the choice of LDO isn't a bad choice due to its simplicity. and since it's a fixed voltage regulator it's also rather simple since this doesn't require a voltage divider at the output. However, for future considerations, it wouldn't be a bad idea to look into buck converters for their efficiency. However, it is important to note that a buck converter is a switching regulator that can cause switching noise itself. I would need to see if the switching noise is a big deal or not for the application. 

# Reverse Polarity Protection 

The original schematic used Schottky diodes, which are fine but they bring a voltage drop that wasn't favorable. It even caused some problems since the voltage drop brought in a problem because it would bring the voltage below the minimum vin specs for the CAN transceiver. This required the use of a Schottky diode that had a low voltage drop. Ideally, this problem could be easily avoided if the PCB moved to a MOSFET-based polarity protection system. 

![reverse polarity](https://github.com/WilliamLim781/PCB_practice/assets/113472670/d2606030-37af-496f-9c7f-1a441c68183c)

the picture provides an example of how to implement a MOSFET-based polarity protection.

# Power Selection

This one is a pretty tricky problem that I'm not sure how to solve but I think this idea might work.

![Power selection](https://github.com/WilliamLim781/PCB_practice/assets/113472670/87a389a3-9693-4030-8c2d-74edf63532ac)

the V_USB will be replaced with the USB power for programming and the V_BATT will be replaced with the USB power connector. the choices are specifically made because of the zener diode. brings a voltage drop and this voltage drop will be more acceptable when using a program USB instead. The reason is that the cable should be used only for programming so things like CAN transceivers (something that has a chance of not working with the voltage drop) don't need to function. The V_BATT doesn't go through the diode so it won't experience a voltage drop like the V_USB so it would be more suitable for a consistent 5V supply. 


