![decoup](https://github.com/WilliamLim781/PCB_practice/assets/113472670/14dce0e6-4b98-4761-8375-c9bf61d8e126)


here is a reference picture provided by ST on how a decoupling capacitor can be wired on a PCB.

This particular picture was taken from the AN4938 application note from ST and is for the H7 line but it applies to most of their boards.

# values
for most STM32 boards a 100nF capacitor will be used for every Vdd, Vbat, and Vdda pin present. In addition, there is also a bulk capacitor included. Vcap capacitors will also use a similar value as well.
<img width="692" alt="decoupling capacitors" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/5853d12a-2f2a-469f-b124-77e089026776">

This picture provides the values and a diagram for VDDA and some other additional power pins that may require a decoupling capacitor.


<img width="672" alt="caps" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/5976cc69-4866-4bfb-be94-401adcc026fa">

Note that there are two different values that you could use for Vcap1 and Vcap2. This is dependent on whether or not the internal voltage regulator is on which is adjustable based on the bypass_reg state. however, some boards do not contain the bypass_reg pin so you can't actually turn on or off the voltage regulator. So the value of 2.2uF for each Vcap pin is going to be what needs to be done.