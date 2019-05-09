This system is separate into two main parts: the hardware and the software part. The hardware part is the combination of many other circuits together to make the  job done. It consists of zero-crossing circuit, firing circuit, temperature sensing circuit and the serial communication protocol with PC. Whereas the software part is the programming part which does the computation of firing times, interaction with hardware, communication with PC and debugging.

## Internal Circuit of Basic Oven
A new oven is purchased and its original system is replaced with our created system. The oven is tore apart to study and analyze how the internal circuit of the oven works. Figure 2.1 shows the schematic of the uncustomized oven.
<p align="center">
<img src="https://user-images.githubusercontent.com/26379432/57429229-f89bdd00-725d-11e9-9053-c3245b91e8bc.PNG" height="300" width="600">
</p>
<p align="center">
Figure 2.1: Schematic of the uncustomized oven.
</p>
AC1 is the AC power supply that supplies 240V<sub>ac</sub> to the system. As the oven is a convection oven, it has a motor (M1) to drive the fan (M2) built in the back of the oven to blow warm air all around the inside of the oven, promoting rapid and even heating. As mentioned above, the oven is control by the thermostat(U1) to either turn on or off the heating elements. The heating elements are placed on top (R1 and R3) and bottom (R2 and R4) of the oven. The oven has another function which is to choose whether to turn on only the top, only the bottom or both heating elements. The switch SW1 and SW2 are the controller for that. The lamp (LA1) are basically just an lighting to indicate whether the oven is on or off.

##  Reflow Oven System
The circuit system is broke down into several small parts so that it can be easily to analyze. Each block diagram represented one part. By doing analysis, it is better to know well how the systems work. Also if there are issues faced, it can be analyzed the professional way but not just tinkering and hacking the way to get things to work. Thus basic experiments is carried out first and started to build from there. Figure 2.2 shows the block diagram of the reflow oven system. <br /><br />
<p align="center">
<img src="https://user-images.githubusercontent.com/26379432/57430083-1585df80-7261-11e9-9008-571e13c9044f.png" height="450" width="900">
</p>

<p align="center">
Figure 2.2: Block diagram of the reflow oven system.
</p>
It consists of high power zone and low power zone. The high power is the zone where it is 240V<sub>ac</sub>. Extreme care and safety must be at the highest priority. The low power zone is where it is 3.3V to 4V that is the MCU maximum input voltage. Any voltage higher than that will cause permanent damage to the chip. In order to prevent high power from affecting the system receiving the signal, optocoupler, **4N25**, is used between the two zones. The MCU used is **STM32F103C8** and the development board is **STM32 Smart V2**.

User will set the percentage of power delivers to the heating element by changing it on the GUI on PC. The value is then transferred to the MCU by serial communication using USB and computation is done on the MCU before sending out to the TRIAC using timer output compare mode. The TRIAC is then triggered on the specific period to allow the current flow into the heating elements. There is also a temperature sensor to monitor the temperature changes inside the oven. These will be discussed further on the coming topic.

