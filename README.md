# Design-and-Simulation-of-a-CMOS-OR-Gate-Using-LTspice
Overview

This project demonstrates the design and simulation of a CMOS OR Gate using LTspice XVII. The OR gate is implemented using CMOS logic by combining a NOR gate followed by an inverter stage.

The project focuses on:

CMOS logic gate implementation
LTspice circuit simulation
Waveform analysis
Logic verification using transient analysis
Project Information
Project Title: CMOS OR Gate Simulation on LTspice
Student: Retik Ranjan Srivastava
Department: Electronics & Telecommunication Engineering
College: Bharati Vidyapeeth College of Engineering, Pune
CMOS OR Gate Concept

CMOS technology uses complementary:

PMOS transistors for Pull-Up Network (PUN)
NMOS transistors for Pull-Down Network (PDN)

A direct CMOS OR gate is implemented as:

OR = NOT(NOR)

So the circuit consists of:

CMOS NOR Gate
CMOS Inverter

Boolean Expression:

Y = A + B

Implemented as:

Y = NOT(A NOR B)
Circuit Components
Component	Description
M1, M2	PMOS transistors (series pull-up network)
M3, M4	NMOS transistors (parallel pull-down network)
M5	PMOS transistor for inverter
M6	NMOS transistor for inverter
VDD	5V DC supply
Input A	Pulse voltage source
Input B	Pulse voltage source
Input Signal Configuration
Input A
PULSE(0 5 0 1n 1n 5n 10n)
Frequency: 100 MHz
Input B
PULSE(0 5 0 1n 1n 10n 20n)
Frequency: 50 MHz
Simulation Command
.tran 100n
Truth Table
A	B	Output Y
0	0	0
0	1	1
1	0	1
1	1	1
Simulation Results

The LTspice simulation confirms:

Output becomes HIGH whenever A or B is HIGH.
Output becomes LOW only when both inputs are LOW.
Proper CMOS switching behavior.
Low static power dissipation.
Rail-to-rail voltage swing.
Key Features
Low power CMOS design
Correct OR gate logic operation
Transient waveform analysis
Propagation delay observation
LTspice based simulation
Software Used
LTspice XVII

Official Website: urlLTspice XVIIhttps://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html

References
Digital Integrated Circuits – Rabaey
Microelectronic Circuits – Sedra & Smith
CMOS VLSI Design – Weste & Harris
LTspice Documentation
Author

Retik Ranjan Srivastava
Electronics & Telecommunication Engineering
Bharati Vidyapeeth College of Engineering, Pune
