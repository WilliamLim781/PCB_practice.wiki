## Function 
This pin is used to either enable or disable the Power Down on Reset (PDR), Power on Reset (POR), and Brownout Reset (BOR).

## Modes

When the pin is set HIGH, the PDR, POR, and BOR features are enabled.

When the pin is set LOW, all the features are disabled.

# PDR
serves as a reset function when the supply voltage drops below a certain level. Typically this is 3.3v. The whole reason for this is to ensure that the microcontroller will only function as intended. Low voltage supplies can make the MCU unpredictable which can make it more problematic if left on since it will behave unpredictably.

# POR
Ensures that the device starts in a known state when power is first applied or after a power loss. Basically, it makes sure that all registers, counters, and other hardware elements are in a predefined state. In doing this, the MCU can be powered on a known state and behave predictably. Note that since this is occurs on resets things stored in RAM and in other peripheral devices and subsystems also have certain parts of their memory wiped.

# BOR

A brownout occurs when the voltage supplied is under the minimum voltage to keep the system operating. Brownouts duration depends on what is happening to the system and can typically last anywhere from a few millisecond to a few minutes. the more common problem tends to be when the power demand is too high for the system to provide so voltage drops as a consequence.

The effects of a brownout can vary but some of the common ones are
* reduced performance - the device will run slower due to voltage being undersupplied
* Data Loss or corruption - typically occurs to RAM and any other volatile memory
* Equipment Damage - this occurs when there is a prolonged duration of a brownout. This will typically occur on sensitive devices

# implementation
If you just want a simple implementation you can just tie the PDR_ON pin to 3.3v and that will enable all protective features. On the other hand,
if you want an external Voltage supervisor you can connect the external voltage supervisor to the PDR_ON pin. The picture below provides a way to implement an external power supervisor.

![PDR_on](https://github.com/WilliamLim781/PCB_practice/assets/113472670/40f69559-1a1f-4dbf-b1a0-58c1f2dece60)

If none of these protective features are desired you can just connect PDR_ON to GND and effectively disable all protective features previously discussed.

