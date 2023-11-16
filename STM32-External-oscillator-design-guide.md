# Resources
link to the AN2867 application note for designing external oscillators for STM32-based board. The link for the application note is linked below.

https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf


# fundamentals
the clock used in most IC chip designs is a pierce oscillator, which comprises of an inverter, resistor, crystal, and two capacitors. A basic schematic of the converter is shown below.

![PierceOscillator](https://github.com/WilliamLim781/PCB_practice/assets/113472670/d0505d07-df4f-4030-b8c1-e4de410455ed)

typically when you have a microcontroller the inverter and the resistor is already added to the diagram so you don't need to add those to your circuit. when looking specifically in the stm32 application note AN2867, section 3.1, the diagram demonstrates both the resistor and the inverter are being included in the microcontroller

<p align="center">
![stm32pierceoscillator](https://github.com/WilliamLim781/PCB_practice/assets/113472670/fa5f9ee6-eccd-4320-b7b2-d9c78e24bd66)
</p>




# Links to resources used

- https://en.wikipedia.org/wiki/Pierce_oscillator
-https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf

