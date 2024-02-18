![decoup](https://github.com/WilliamLim781/PCB_practice/assets/113472670/14dce0e6-4b98-4761-8375-c9bf61d8e126)


here is a reference picture provided by ST on how a decoupling capacitor can be wired on a PCB.

This particular picture was taken from the AN4938 application note from ST and is for the H7 line but it applies to most of their boards.

# values
for most STM32 boards a 100nF capacitor will be used for every Vdd, Vbat, and Vdda pin present. In addition, there is also a bulk capacitor included. Vcap capacitors will also use a similar value as well.
<img width="692" alt="decoupling capacitors" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/5853d12a-2f2a-469f-b124-77e089026776">

