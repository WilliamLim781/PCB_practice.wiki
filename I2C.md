I2C requires a pull-up resistor due to the nature of how I2C as a communication protocol is done. I2C SDA and SCL pins tend to be open-drain configurations that require pull-up resistors to provide a stable biasing for the logic level. The value of the resistor matters and tends to range from 2.2K to 10K. Faster I2C speeds require a small value for the pull-up resistor and slower speeds can get away with larger resistors. I chose to go with 2.2k resistors because I wanted the board to have the choice to move at a faster speed on the I2C line. Currently, the sensors that are using the I2C line are using a normal speed. However, I wanted to leave the possibility to change the bus to a 400Khz so I choose to use the lower resistor value. 

A tradeoff for this decision is that with the choice of lower resistors, you will have more current draw compared to if you use the 10K resistor

 

![Screenshot 2024-01-19 143442](https://github.com/WilliamLim781/PCB_practice/assets/113472670/694bc6b8-49f7-47fc-a46e-009266863320)
