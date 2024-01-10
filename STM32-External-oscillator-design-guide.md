# Resources
link to the AN2867 application note for designing external oscillators for the STM32-based board. The link for the application note is linked below.

https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf


# fundamentals
the clock used in most IC chip designs is a pierce oscillator, comprising an inverter, resistor, crystal, and two capacitors. A basic schematic of the converter is shown below.

![PierceOscillator](https://github.com/WilliamLim781/PCB_practice/assets/113472670/d0505d07-df4f-4030-b8c1-e4de410455ed)

typically when you have a microcontroller the inverter and the resistor are already added to the diagram so you don't need to add those to your circuit. when looking specifically in the stm32 application note AN2867, section 3.1, the diagram demonstrates both the resistor and the inverter are included in the microcontroller

<p align="center">

![stm32pierceoscillator](https://github.com/WilliamLim781/PCB_practice/assets/113472670/fa5f9ee6-eccd-4320-b7b2-d9c78e24bd66)

</p>

# calculations

The AN2867 application note by ST provides equations that can help you decide and calculate the required capacitor values. In most cases C1 = C2 for simplicity as it makes calculating them easier. 
<p align="center">

<img width="466" alt="equation" src="https://github.com/WilliamLim781/PCB_practice/assets/113472670/38c2ddd2-d03f-4c4a-b148-bddb3b9edbb7">

</p>

load capacitance is a specification in the oscillator datasheet you want to use. Stray capacitance on the other hand, is a little bit more tricky to get. You need to measure the stray capacitance of the PCB in order to dictate what that value is which can be tricky since you will more than likely not have the board in hand to test. Typically I see that most of the time stray capacitance will revolve around the 1 - 10 pf farad range so I approximate stray capacitance to be 5 pf. now all you need to do is solve for C1 and C2 where C1 = C2.

# Remarks
AN2867  states that when choosing a capacitor value you should "try to select a crystal with a lower ESR and/or a lower CL" whether or not this will have an impact on your oscillator really depends on your design and if you want to be extra safe consider following the application note

# Links to resources used

- https://en.wikipedia.org/wiki/Pierce_oscillator
-https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf

