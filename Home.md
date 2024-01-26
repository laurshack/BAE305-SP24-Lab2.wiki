# Lab 2 Report - For Good Measure: Basic Circuits 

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

#### Series Circuit

1. Build the following circuit by soldering the components to a solder breadboard.

![SERIES](https://github.com/laurshack/BAE305-SP24-Lab2/blob/main/Lab2Series.JPG)

2. Solder a pair of cables to the terminals of R1 and R3 in order to connect the power supply and DMM.


### Objective 2: Analyze a circuit to verify Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits. 
>
* Task 1 - To verify the validity of KVL and KCL laws. 
* Task 2 - To apply the superposition and Thevenin’s theorems to the analysis of electrical circuits. 
* Task 3 - To confirm the validity of Thevenin’s and superposition theorems. 

#### Part 1 - Series Circuit
>
Use the circuit built in the previous part, follow the following steps:
1. Using DMM verify resistor values.
2. Set the DC Power Supply at 10VDC and connect it to the circuit.
3. Using DMM (check DMM settings), measure the voltage drop across each resistor in the above
circuit.
4. Check the DMM settings AND LEAD CONNEXION and measure the current in the circuit.
5. Record the results on a table.

#### Part 2 - Parallel Circuit
>
Part 2.1 - KCL
1. Build the following circuit on a regular breadboard.

![Bigcircuit](https://github.com/laurshack/BAE305-SP24-Lab2/blob/main/Lab2Circuit.JPG )

2. Verify that the DCPS is within .1V of the stated voltage.
3. Using DMM verify resistor values.
4. Measure and record the voltage (VL) drop across R5.
5. Measure and record the current (IL) through R5.
6. Remove R5. Circuit should look like below. Notice that I3 only goes through R4 now. It is no longer
split with R5.

![image](https://github.com/Rebeccastacy/picture/assets/156240511/17fa7973-7238-4d55-8e94-10fa667a7f5a)

7. Measure and record the currents I1, I2, I3 without R5 in the circuit. Please make sure to take the
direction of the current flows into account.

Part 2.2 - KVL

1. This part starts with R5 still removed! 
2. Using the DMM measure and record the voltage drop across all resistors. R1, R2, R3, R4

Part 2.3 - Thevenin's Theorem

1. Thevenin’s Theorem states that all linear circuits, regardless of number of components, can be
expressed as a circuit with one equivalent voltage source and one equivalent resistance. Once
you reach this section of the lab, confer with the instructor to determine how to calculate these
values.
2. Calculate RTH, VTH, IN, VL, and IL using the previously measured values for R1, R2, R3, and R4.
3. Compare with previously measured results for IL and VL.


![](https://github.com/laurshack/BAE305-SP24-Lab2/blob/main/wiki%20images/Thevenin.JPG)


## Results

All data was collected using Fluke DMM.

### Part 1 - Series Circuit
<img src="https://github.com/laurshack/BAE305-SP24-Lab2/assets/156240511/5898209e-44ba-4099-afd9-fc10f636d3b1" width=30% height=30%>

#### Resistor values
|Resistor | Expected Value | Measured Values |
|:----:|:----:|:----:|
| R1| 1kΩ | 0.988kΩ |
| R2 | 2.2kΩ | 2.18kΩ |
| R3 | 5kΩ | 51kΩ |

**  For R3 we used a 50kΩ resistor (green, brown, orange, gold) instead of the required 5kΩ resistor (green, brown, red, gold).


#### Voltage drops
| Component | Voltage Measured | Sum |
|:---:|:---:|:---:|
|Power Supply|9.88V|9.96V|
|R1|0.183V|9.8V|
|R2|0.402V|9.4V|
|R3|9.42V|0V|

Task 1: KVL states that the sum of all voltage changes within a circuit must equal 0. 
Using the Series circuit KVL was analyzed,

The sum of all voltage changes within the circuit was equal to 0. This aligns with KVL laws.

KCL States that the sum of currents flowing into and out of a node must be equal to 0.

#### Current Across Circuit
| Measured | Calculated |  
|:----:|:----:|
|0.2mA | 0.188mA |

<h4 align="center">Current Calculation</h4>
<h4 align="center">$V = IR$</h4>
<h4 align="center">$R_{tot} = 1kΩ  + 2.2kΩ  + 50kΩ  = 53.2kΩ$</h4>
<h4 align="center">$V = 10V$</h4>
<h4 align="center">$I = 10V/53.2kΩ  = 0.188mA$</h4>

### Part 2 - Parallel Circuit

With $R_{5}$:

<img src="https://github.com/Rebeccastacy/picture/assets/156240511/d97b112c-6bb2-45b3-b9a4-88bbe7431f8e" width=30% height=30%>


Without $R_{5}$:

<img src="https://github.com/Rebeccastacy/picture/assets/156240511/ba29eac5-c22a-47ea-af40-90c9e3eda4d6" width=30% height=30%>


#### 2.1 - KCL

#### Resistor values
| Resistor | Color code | Expected Resistance (KΩ) | Measured Resistance (KΩ) |
|:--------:|:----------:|:-----------------------:|:-----------------------:|
|   R1     | yellow, purple, red, gold | 4.7 +/- 5% | 4.633 |         
|   R2     | blue, gray, red, gold  | 6.8 +/- 5%   | 6.7 |
|   R3     | brown, green, orange, gold | 15 +/- 5% | 14.77 | 
|   R4     | red, red, yellow, gold | 220 +/- 5% | 218.5 | 
|   R5     | red, red, red, gold | 2.2 +/- 5% | 2.186 | 

#### Voltage across/Current through $R_{5}$
| | Measured |
|:----|:----:|
| $V_{L}$ | 2.985V |
| $I_{L}$ | 1.38mA |

#### Currents

| Currents | Measured Currents | Calculated Currents |
|:----:|:----:|:----:|
| $I_{1}$ | 0.43mA | 0.415mA |
| $I_{2}$ | 0.39mA | 0.461mA |
| $I_{3}$ | 0.02mA | 0.0457mA |

#### 2.2 - KVL

| Voltage | Measured Magnitude | Calculated Voltages |
|:----:|:----:|:----:|
| $V_{R1}$ | 1.918V | 1.95V |
| $V_{R2}$ | 2.526V | 3.13V |
| $V_{R3}$ | 5.562V | 6.92V |
| $V_{R4=R5}$ | 8.09V | 10.1V |

#### Part 2.3 - Thevenin

|  | Calculated |
|:----:|:----:|
| $V_{TH}$ | 8.09V |
| $R_{TH}$ | 24.53kΩ |
| $I_{N}$ | 0.329 mA |
| $V_{L}$ | 3.91V |
| $I_{L}$ | 0.330mA |

## Discussion
***Discussion Question 1:*** How much power does each resistor dissipate? Each branch? Total power? Is the power in equal to the power out? 

Using $P=IV=I^2R = v^2/R$

Resistors:

$P_{R1} = 0.8247mW$

$P_{R2} = 0.898514mW$

$P_{R3} = 0.8247mW$

$P_{R4} = 0.2975mW$

Branches:

$P_{branch1} = 0.8247mW$

$P_{branch2} = 1.7232mW$

$P_{branch3} = 0.8247mW$


 $P_{total} = 3.3726mW$

 $P_{in}$ is less than $P_{out}$.  



***Discussion Question 2:*** Does $I_{TH} = I_{L}$?
>
In this circuit, both $I_{TH}$ and  $I_{L}$ are found by calculating the current through the the load using Ohms law and the Thevenin Voltage Theorem, so they would result in the same value. 

 


## Conclusion
In this lab, several topics were touched on. These included soldering, KCL, KVL, and Thevenin circuit analysis. Working with soldering was meant to introduce the practice to students. Working with KCL and KVL helped students review these important concepts both in theory and in practice. Kirchhoff's laws are important to use when developing circuits, they can be used to analyze the amount of voltage or current at a point. This is notable because some components must operate at specific voltages of currents. The use of Thevenin theorem is also important when analyzing circuits.


