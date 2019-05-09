This chapter will discuss about the hardware or component used to build the entire
system circuit. The behaviour of each circuit is studied and analyzed before building by starting from
simple experiment.

* [Optocouple](#Optocouple)
* [Zero-Crossing Circuit](#Zero-Crossing-Circuit)
* [TRIAC](#TRIAC)
* [Thermocouple and Temperature Sensor](#Thermocouple-and-Temperature-Sensor)
* [ST-Link V2](#ST-Link-V2)

### Optocouple
Optocoupler is used to prevent the high power from affecting the system receiving the
signal on the low power side. Opto-coupler consist of a LED that emits infra-red light
and a photo-sensitive semiconductor device to receive the signal.
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57431789-8085e500-7266-11e9-9745-5dcbacd1f6ab.png" height="150" width="300">
</p>
<p align='center'>
Figure 3.1: 4N25 optocoupler and its symbol.
</p>

There are many cases where in a same circuit, consist high voltage area and low voltage area to drive the respective components. In order to protect the components from the circuit that used low voltage (if something went wrong), an opto-coupler is used. In this system, **4N25** is used as its isolation voltage can go up 5000 V<sub>RMS</sub> which is more than enough for the system.
### Zero-Crossing Circuit
Zero-crossing circuit, as the name indicated, is to detect when there is zero voltage crossing signal. It will generate a sync pulse related to the AC phase angle (see Figure 3.2). It will be very useful to determine the time when to fire the pulse with TRIAC. 
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57432026-381af700-7267-11e9-9f46-ec1aad18bfc0.png" height="275" width="325">
</p>
<p align='center'>
Figure 3.2: Relationship between zero-crossing pulse with a sinusoidal wave.
</p>

An isolated zero-crossing circuit is built in this system. Figure 3.3 shows the schematic of the zero-crossing circuit. 
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57432319-1ec67a80-7268-11e9-9f2b-87530df33b15.PNG" height="350" width="550">
</p>
<p align='center'>
Figure 3.3: Isolated zero-crossing schematic.
</p>
Component selection is discussed as: D1 acts as a reverse polarity protection diode so that current will be allowed to flow through the optocoupler on the half positive and block on the negative half cycle of sinusoidal wave. Thus it must be able to sustain the peak reverse voltage expected on the mains, 240 V<sub>RMS</sub>. IN4005 is used as its maximum repetitive reverse voltage is 600 V<sub>RMS</sub>. 

The LED drive current of the optocoupler is around 1.3 mA, and is defined by the 650 mV voltage drop over the 470 Ω value of R6. Increasing this current is certainly possible, but will also proportional change in other components as all the currents will proportionally scale.

Value for C2 as the reservoir capacitor is 4.7 μF. The rated voltage must exceed the 8.2 V zener voltage. The available charge current is limited by R4 and R5 and the need to keep high efficiency. R4 and R5 is connected as parallel to reduce the power dissipation and the choice of them is directed by the average current balance. If the resistance is too low, LED current for optocoupler will be limited by them and not by the current source. 

The current drawn over the positive half-wave dominates. Over this period a constant current of 1.3 mA is drawn by the LED. To ensure the voltage is well stabilized by the zener diode about as much current must flow through the zener.
Over the same period the average current through R4 and R5 can be approximated as the RMS voltage of the mains divided by the total resistance of R4 and R5. Thus 56 kΩ is selected.

Two NPN transistors, Q1 and Q2 form a constant current sink. Local negative feedback yields a constant voltage over R6 (this is the base-emitter voltage of Q1, some 650 mV at the design operating point), and as consequence a constant
current through R6. If the current gain of both transistors is high enough this is about equal to the collector current of Q2 and the LED current.

The power line turns on the current controlled switch during the positive
half-wave, when the current through the total resistance of R1, R2 and R3 is sufficient to power up the base of Q2. During the negative half wave the Q2 base voltage is forced to about -0.65 V as the base-collector junction of Q1 is forward biased, clamping the mains voltage.

Q1 and Q2 operate at V<sub>CE</sub><10 V and I<sub>c</sub>≈1 mA. High current gain is desired. The **MPS-2222A** shown in Figure 3.3 is a reasonable choice; a large number of alternatives is available. 

R7 acts as an pull up resistor, which when the transistor in optocoupler saturated (which will acts as a short circuit), it connects the the MCU input pin directly to the ground. The current flows through the resistor to the ground, which the MCU will read a logic low. When the transistor is cut-off (which acts as an open circuit), a small amount of current will flow between V<sub>CC</sub> and the input pin but not to the ground. Thus the MCU will read a logic high which is close value to V<sub>CC</sub>. The value of R7 can be compromise and 10 k will be reasonable for most design. 
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57433085-1ec77a00-726a-11e9-9c12-a7aa80a82f6f.png" height="250" width="450">
</p>
<p align='center'>
Figure 3.4: Zero-crossing waveform.
</p>
Figure 3.4 shows the waveform generated by the zero-crossing circuit (grey trace). When in the half positive cycle, the current is conducted and caused the transistor to saturate. Thus during half positive cycle, the MCU input pin received logic low. The current is blocked by the diode during the half negative cycle and hence the transistor is cut-off. The input pin will then receive low during that period of time. 

The zero crossing signal is used to generate a trigger on MCU when the rising edge is detected. The trigger is used to notify the MCU to compute the firing times. This will be discuss further on Chapter 4.
### TRIAC
TRIAC, from triode for alternating current, is an three-terminal semiconductor device to control current flow. When triggered, it allows current to conduct through it in either direction. TRIAC acts like a switch which is to turn on or off the circuit. In order to allow current to pass through it, the current applied to the Gate must be greater than the gate trigger current, **I<sub>GT</sub>** and vice versa.  **I<sub>GT</sub>** is different for different TRIAC model. **BTA16-600B** is used here which its maximum **I<sub>GT</sub>** is 50 mA.
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57433375-e5dbd500-726a-11e9-942a-3e4bd4bbc2d5.png" height="170" width="300">
</p>
<p align='center'>
Figure 3.5: TRIAC BTA16-600 and its symbol.
</p>
BTA16-600B is a snubberless Triac which is very important to improve the turn off behaviour as there is a risk of spurious triggering after conduction if the slope of the decreasing current dI/dt, is too high, and/or the if the slope of the reapplied voltage, dV/dt, is too high. Snubberless TRIACs present a (dI/dt)c at least 2 times higher than for standard TRIACs. It countered or reduced the EMI and switching transients, i.e., voltage and current spikes, produced by the rapid switch associated with a Triac or similar components. Figure 3.7 shows the circuit built to trigger TRIAC when the MCU sent the pulse.<br /><br />
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57433797-f2acf880-726b-11e9-89f4-e642b02405ed.PNG" height="400" width="550">
</p>
<p align='center'>
Figure 3.7: Schematic of the triggering TRIAC’s circuit.
</p>

The firing circuit uses 14.14 V<sub>peak</sub> as mains. Figure 3.8 shows the isolated-transformer used to convert the voltage of 240 V<sub>RMS</sub> to 10 V<sub>RMS</sub> which is 14.14 V<sub>peak</sub>.

<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57434239-23d9f880-726d-11e9-8d53-0e0d70b2ddae.jpg" height="200" width="250">
</p>
<p align='center'>
Figure 3.8: 240-14.14 V<sub>AC</sub> auto transformer.
</p>

D2 must be able to sustain the peak reverse voltage of mains. C1 value is selected which is not too big nor too small as if is too big, the capacitor takes times to charge up whereas too small will not have enough charges to supply the circuit. Note that the capacitor is only charged up on the positive half cycle of mains. 

R3 and R4 forms a voltage divider to make sure the voltage into the optocoupler transistor would not exceed the absolute maximum rating. In order to activate the TRIAC, the I<sub>GT</sub> is set to not greater than 50 mA (see datasheet). 270 Ω is selected for R1 to make sure I<sub>GT</sub> does not exceed 50 mA when the Q1 is saturated. Here, 36 mA current is conducted to the gate of TRIAC.

When MCU sends a pulse (3.3V), the transistor inside the optocoupler will be saturated. C1 that has been charged up will then release the charge to let the current flows into the base of Q1. Q1 is saturated, the current will then flow through the collector into the gate of the Triac. The Triac is then switched on, allowing the current to flow through and hence the lamp lights up. Figure 3.9 shows the waveform of the voltage probed on MT2 of Triac when the firing power is 50 %. The power percentage takes one full cycle as reference. Thus 50 % will be half of the positive half cycle and another half of the negative half cycle which 1/4 + 1/4 = 1/2 power.

The voltage drop occurred when there is firing pulse. The firing pulse will trigger the gate of the Triac. And when the voltage drop, it indicates that current is conducting through the Triac. When the pulse goes off, the Triac gate is "off" but the Triac will latched until the mains voltage is 0 (zero-crossing).

<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57434244-263c5280-726d-11e9-9f9d-5bcb4d318aae.png" height="400" width="550">
</p>
<p align='center'>
Figure 3.9:  Waveform of voltage across Triac and pulses from MCU firing at 50 % of power. 
</p>

### Thermocouple and Temperature Sensor
Thermocouple is a device used to sense the temperature. It is made up of the dissimilar electrical conductors which formed electrical junction. When the temperature is different, due to thermoelectric effect, a temperature-dependant voltages is produced which can be interpreted to measure temperature. Figure 3.10a shows the K-type thermocouple used in the system.

<p align="center">
  <img src="https://user-images.githubusercontent.com/26379432/57435912-2e968c80-7271-11e9-8867-9b36e3cd41e7.jpg" height="180" width="180" />&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
  <img src="https://user-images.githubusercontent.com/26379432/57435927-38b88b00-7271-11e9-983f-057a3087e423.jpg" height="180" width="180" /> 
</p>
<p align="center">
(a) K-type thermocouple &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp;  &nbsp; &nbsp;  &nbsp; &nbsp; (b) MAX6675
</p>
<p align="center">
Figure 3.10: Thermocouple and temperature sensor.
</p>
There are many type of thermocouple available. Each type of thermocouple is made up of different material. For instance, K-type is made up of Nickel-Chromium; J-type is made of Iron/Constantan, and T-type is made of copper/constantan. In this system, K-type thermocouple is used which is the most common one. It is inexpensive, reliable, accurate and has a wide temperature range. Its temperature range is from -270 to 1260 degree Celcius. 

Thermocouple works closely with the temperature sensor. Figure 3.10b shows MAX6675 that is used as the temperature sensor module. The MAX6675 is a sophisticated thermocouple-to-digital converter with a built-in 12-bit analog-to-digital converter (ADC). The MAX6675 also contains cold-junction compensation sensing and correction, a digital controller, an SPI-compatible interface, and associated control logic. The MAX6675 is designed to work in conjunction with an external microcontroller. Figure 3.11 shows the wire connection of MAX6675 with the MCU.

<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57437047-8df59c00-7273-11e9-99ea-161ac422dbc1.png" height="250" width="300">
</p>
<p align='center'>
Figure 3.11: Wire connection between MAX6675 and MCU
</p>

The MAX6675 processes the reading from the thermocouple and transmits the data through a serial interface. Figure 3.12 shows the SO output and Figure 3.13 shows the serial interface protocol. Force CS low to output the first bit on the SO pin. A complete serial interface read requires 16 clock cycles. Read the 16 output bits on the falling edge of the clock. The first bit, D15, is a dummy sign bit and is always zero. Bits D14–D3 contain the converted temperature in the order of MSB to LSB. Bit D2 is normally low and goes high when the thermocouple input is open. D1 is low to provide a device ID for the MAX6675 and bit D0 is three-state. Bit D2 is normally low and goes high if the thermocouple input is open. In order to allow the operation of the open thermocouple detector, T- must be grounded.
Make the ground connection as close to the GND pin
as possible.

<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57437052-9057f600-7273-11e9-846b-e81f5af76da9.PNG" height="130" width="700">
</p>
<p align='center'>
Figure 3.12: SO output.
</p>

<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57437057-92ba5000-7273-11e9-937f-4b724f5848e3.PNG" height="180" width="700">
</p>
<p align='center'>
Figure 3.13: MAX6675 serial interface protocol.
</p>

### ST-Link V2
The ST-LINK/V2 is an in-circuit debugger and programmer for the STM8 and STM32 microcontroller families. The single wire interface module (SWIM) and JTAG/serial wire debugging (SWD) interfaces are used to communicate with any STM8 or STM32 microcontroller located on an application board. Figure 3.14 shows the connection of the probe and the target.
<p align='center'>
<img src="https://user-images.githubusercontent.com/26379432/57437759-0315a100-7275-11e9-94bf-0d6a013d9876.png" height="450" width="300">
</p>
<p align='center'>
Figure 3.14: Schematic of the probe and target.
</p>
Generic ST-Link V2 programmer is programmed into the Blue Pill STM32F103 board which will convert it to a Black Magic Probe. And the STM32 Smart V2 is used as the target board.
