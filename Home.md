# Lab 5 - Microcontrollers

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
The purpose of this lab is to become familiar with using Arduino to complete basic analytical tasks using basic coding. Different display commands will be used to show information on the Arduino display and internal programs will be run to showcase features available within Arduino. Multiple circuits utilizing different programs will be constructed and analyzed. In order for the information to be analyzed, the Arduino must be coded to display read values using AnalogReadSerial, DigitalReadSerial, and AnalogInOutSerial commands.   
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

The fourth circuit, used to read analog input from a push button and turning on an LED based on that input, was built on the breadboard utilizing the RedBoard, push button, 10 kOhm resistor, 220 Ohm resistor, LED, and wires according the the schematic shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab5/blob/master/Lab%205%20Part%204_schem.png)

The final circuit, used to read analog input from a potentiometer and adjusting the brightness of an LED based on that input, was built on the breadboard utilizing the RedBoard, potentiometer, 220 Ohm resistor, LED, and wires according the the schematic shown below.

![](https://github.com/jtni225/BAE305-Sp19-Lab5/blob/master/Lab%205%20Part%205_schem.png)
# Test Equipment
1. Arduino Software
2. Micro USB cable
# Test Procedures
After constructing the first circuit, as shown in the Assembly section, the Blink program included in the Arduino software, shown below, was uploaded onto the RedBoard via the MicroUSB cable. The program was then run and the blinking LED was observed. 

```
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
The second circuit was then constructed according to the schematic in the Assembly section. The AnalogReadSerial program included in the Arduino software was then modified to display volts in the serial output rather than A/D counts, as shown below. The program was then uploaded to the RedBoard and ran. The potentiometer was adjusted and changes in voltage across the potentiometer were observed in the serial output.

```
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

void loop() {
  // read the input on analog pin 0:
  float sensorValue = analogRead(A0)*5/1023.0;
  // print out the value you read:
  Serial.print("V1 = ");
  Serial.println(sensorValue);
  delay(1000);        // delay in between reads for stability
}
```
The third circuit was then constructed according to the schematic in the Assembly section. The program used for the single potentiometer above was modified again to read the voltage across a second potentiometer and display both voltages in the serial output, as shown below. The program was then uploaded to the RedBoard and ran. Both potentiometers were adjusted and the changes in the voltage across each potentiometer were observed in the serial output.

```
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

void loop() {
  // read the input on analog pin 0:
  float sensorValue = analogRead(A0)*5/1023.0;
  float sensorValue1 = analogRead(A1)*5/1023.0;
  // print out the value you read:
  Serial.print("V1 = ");
  Serial.println(sensorValue);
  Serial.print("V2 = ");
  Serial.println(sensorValue1);
  delay(1000);        // delay in between reads for stability
}
```
The fourth circuit was then constructed according to the schematic in the Assembly section. The DigitalReadSerial program included in the Arduino software was then modified to power on the LED whenever the button was pushed, as shown below. The program was then uploaded to the RedBoard and ran. The button was then activated and deactivated and the LED turning on and off based on the buttons state was observed.
```
int pushButton = 2;

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // make the pushbutton's pin an input:
  pinMode(pushButton, INPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input pin:
  int buttonState = digitalRead(pushButton);
  if (buttonState == HIGH)
  {digitalWrite(LED_BUILTIN, HIGH);}
  else 
  {
  digitalWrite(LED_BUILTIN, LOW);
  }
  delay(100);        // delay in between reads for stability
}
```
The final circuit was then constructed according to the schematic in the Assembly section. The AnalogInOutSerial program included in the Arduino software was then then uploaded to the RedBoard and ran. The potentiometer was then adjusted and the corresponding change in the brightness of the LED was observed.
```
// These constants won't change. They're used to give names to the pins used:
const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to
const int analogOutPin = 9; // Analog output pin that the LED is attached to

int sensorValue = 0;        // value read from the pot
int outputValue = 0;        // value output to the PWM (analog out)

void setup() {
  // initialize serial communications at 9600 bps:
  Serial.begin(9600);
}

void loop() {
  // read the analog in value:
  sensorValue = analogRead(analogInPin);
  // map it to the range of the analog out:
  outputValue = map(sensorValue, 0, 1023, 0, 255);
  // change the analog out value:
  analogWrite(analogOutPin, outputValue);

  // print the results to the Serial Monitor:
  Serial.print("sensor = ");
  Serial.print(sensorValue);
  Serial.print("\t output = ");
  Serial.println(outputValue);

  // wait 2 milliseconds before the next loop for the analog-to-digital
  // converter to settle after the last reading:
  delay(2);
}
```
# Test Results
All results were observed through the functionality of the program and circuit. 
# Discussion
The Blink program made an LED light flash on and off. It did this by setting the voltage of the pin connected to the LED to HIGH (on) or LOW (off), with a delay time in between. The program looped through these commands to make the light flash.  
The Serial Analog Read program allowed for the reading of the voltages across the potentiometer. The program was adjusted to display the voltage in the serial output rather than A/D counts using a simple conversion factor.
Using the Digital Read Serial program, we controlled an LED using a switch. The switch was read by Arduino as a digital signal, "LOW" for off or "HIGH" for on. Using an if statement, we programmed the light to come on (HIGH) when the switch was being depressed (HIGH).  
The Analog In Out Serial program allowed us to change the intensity of the LED using a potentiometer. By varying the resistance of the potentiometer, we changed the voltage input to the LED. The Arduino Board reads the changing voltage as an analog signal and converts it into a numerical value that can then be analyzed in the Arduino code. Decreasing the resistance between the voltage source and the input pin increased the voltage supplied to the LED, thus increasing its intensity.   