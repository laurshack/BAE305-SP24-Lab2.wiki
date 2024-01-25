# Lab 2 Report - For Good Measure: Basic Circuits *****Incomplete***

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy
>
Date: 1/25/2024

## Summary
The purpose of this lab is to go over basic circuits and base knowledge that students should have from previous electrical courses. A few of the concepts reviewed included the basic composition of circuits, Kirchhoff's voltage law (KVL), Kirchhoff's current law (KCL), Thevenin's theorem, and the Superposition Theorem. The result of this project was that the previously mentioned theories were proved in practice. 

## Laboratory Procedure

### Objective 1: Learn soldering techniques by building a simple circuit on a solder breadboard. 
>
* Task 1 - Build a simple soldered circuit. 
* Task 2 - Learn the proper techniques for soldering.

Circuit 1 - Series Circuit

1. Build the following circuit by soldering the components to a solder breadboard.

![SERIES](https://github.com/laurshack/BAE305-SP24-Lab2/blob/main/Lab2Series.JPG)

2. Solder a pair of cables to the terminals of R1 and R3 in order to connect the power supply and DMM.


### Objective 2: Analyze a circuit to verify Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits. 
>
* Task 1 - To verify the validity of KVL and KCL laws. 
* Task 2 - To apply the superposition and Thevenin’s theorems to the analysis of electrical circuits. 
* Task 3 - To confirm the validity of Thevenin’s and superposition theorems. 

Circuit 1 - Series Circuit
>
For the circuit built in the previous part, follow the following steps:
1. Using DMM verify resistor values.
2. Set the DC Power Supply at 10VDC and connect it to the circuit.
3. Using DMM (check DMM settings), measure the voltage drop across each resistor in the above
circuit.
4. Check the DMM settings AND LEAD CONNEXION and measure the current in the circuit.
5. Record the results on a table.

Circuit 2 - Parallel Circuit

1. Build the following circuit on a regular breadboard.

![Bigcircuit](https://github.com/laurshack/BAE305-SP24-Lab2/blob/main/Lab2Circuit.JPG )

2. Verify that the DCPS is within .1V of the stated voltage.
3. Using DMM verify resistor values.
4. Measure and record the voltage (VL) drop across R5.
5. Measure and record the current (IL) through R5.
6. Remove R5. Circuit should look like below. Notice that I3 only goes through R4 now. It is no longer
split with R5.



![](https://github.com/laurshack/BAE305-SP24-Lab2/blob/main/wiki%20images/Thevenin.JPG)




## Results

All data was collected using Fluke DMM.

### Part 1 - Series Circuit
| Resistor | Color code | Expected Resistance (Ω) | Min allowable value (Ω) | Max allowable  value (Ω) | Measured Resistance (Ω) |
|:--------:|:----------:|:-----------------------:|:-----------------------:|:------------------------:|:-----------------------:|
|   R1     | Red, black, orange, gold    | 20000 +/- 5%   | 19000   | 21000   | 19770   |          
|   R2     | Brown, black, orange, gold  | 10000 +/- 5%   | 9500    | 10500   | 9950    |
|   R3     | Red, red, black, gold       | 22 +/- 5%      | 20.9    | 23.1    | 21.9    |
|   R4     | Orange, orange, green, gold | 3300000 +/- 5% | 3135000 | 3465000 | 3378000 |


### Part 2 - Parallel Circuit
| Capacitor | Expected Capacitance (Ω) | Tolerance | Measured Capacitance (μF) | Polar? |
|:---------:|:------------------------:|:---------:|:-------------------------:|:------:|
|    C1     | 100     | +/- 2%  | 97.4    | Yes  |          
|    C2     | 100     | +/- 2%  | 106.4   | Yes  | 
|    C3     | 0.01    | +/- 10% | 0.0103  | No   | 
|    C4     | 0.001   | +/- 10% | 0.00129 | No   | 


Task 1: KVL states that the sum of all voltage changes within a circuit must equal 0. 
Using the Series circuit KVL was analyzed,
| Component | Voltage Measured | Sum |
|:---:|:---:|:---:|
|Power Supply|9.88V|9.96V|
|R1|0.183V|9.8V|
|R2|0.402V|9.4V|
|R3|9.42V|0V|

The sum of all voltage changes within the circuit was equal to 0. This aligns with KVL laws.

KCL States that the sum of currents flowing into and out of a node must be equal to 0.

## Discussion
***Discussion Question 1:*** How much power does each resistor dissipate? Each branch? Total power? Is the power in equal to the power out? 
>


***Discussion Question 2:*** Does $I_{TH} = I_{L}$?
> 
 


## Conclusion
In this lab, several topics were touched on. These included soldering, KCL, KVL, and Thevenin circuit analysis. Working with soldering was meant to introduce the practice to students. Working with KCL and KVL helped students review these important concepts both in theory and in practice. Kirchhoff's laws are important to use when developing circuits, they can be used to analyze the amount of voltage or current at a point. This is notable because some components must operate at specific voltages of currents. The use of Thevenin theorem is also important when analyzing circuits.


