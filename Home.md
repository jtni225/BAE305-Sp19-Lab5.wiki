# Lab 1 - Microcontrollers

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.
# Materials
1. RedBoard
2. Two Potentiometers
3. Button
4. LED
5. 220 Ohm Resistor
6. 10 kOhm Resistor
7. Various wires
8. Breadboard
# Assembly Procedures
The first circuit, used to blink an LED, was built on the breadboard utilizing the RedBoard, LED, 220 Ohm resistor, and wires according the the schematic shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab5/blob/master/Lab%205%20Part%201_schem.png)

The second circuit, used to read analog input from a potentiometer, was built on the breadboard utilizing the RedBoard, potentiometer, and wires according the the schematic shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab5/blob/master/Lab%205%20Part%202_schem.png)

The third circuit, used to read analog input from two potentiometers, was built on the breadboard utilizing the RedBoard, both potentiometers, and wires according the the schematic shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab5/blob/master/Lab%205%20Part%203_schem.png)

The final circuit, used to read analog input from a push button and turning on an LED based on that input, was built on the breadboard utilizing the RedBoard, push button, 10 kOhm resistor, 220 Ohm resistor and wires according the the schematic shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab5/blob/master/Lab%205%20Part%204_schem.png)
# Test Equipment
1. Arduino Software
2. Micro USB cable
# Test Procedures
After constructing the first circuit, as shown in the Assembly section, the Blink program included in the Arduino software, shown below, was uploaded onto the RedBoard via the MicroUSB cable and the program was run. 

```arduino
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
The second circuit was then constructed
# Test Results
What are your results?
# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?