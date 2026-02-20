# Lab 4 – The Brain: Microcontrollers

**Group Members:** Logen Dykes, Katelyn Grider

**Date Submitted:** February 23, 2026

---

# Introduction

The purpose of this laboratory experiment was to introduce the fundamentals of microcontrollers using the Arduino platform. In this lab, we used the SparkFun RedBoard and the Arduino IDE to write and upload programs to control electronic components.

The experiment focused on blinking and timing control of an LED, reading analog inputs, converting analog signals to digital values, and using Pulse Width Modulation (PWM) to simulate analog output.

A microcontroller acts as the “brain” of an embedded system. By combining hardware (LEDs, resistors, potentiometers, photoresistors) with software (Arduino code), we observed how digital systems interact with real-world analog signals.

---

# Methods

## Equipment

* SparkFun RedBoard
* Breadboard
* Computer with Arduino IDE
* 330 Ω resistor
* 10 kΩ resistor
* 10 kΩ potentiometer
* Photoresistor
* LED
* Oscilloscope

---

# Part 1 – Blinking an LED

## Procedure

1. Connected the RedBoard to the computer via USB.
2. Selected **Tools → Board → Arduino Uno**.
3. Selected the correct COM port.
4. Opened: `File → Examples → Basics → Blink`
5. Uploaded the program.
6. Connected a 330 Ω resistor and an LED in series to Pin 13 and Ground.

---

## Major Program Sections

```cpp
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

### Program Structure Explanation

* **Declarations** – Define pin numbers and variables (if needed).
* **setup()** – Runs once at startup. Initializes pin 13 as an output.
* **loop()** – Runs repeatedly. Turns the LED on and off with delays.


---

# Part 2 – Controlling LED with Potentiometer

## Procedure

1. Kept LED circuit connected.
2. Connected potentiometer:

   * One side → 5V
   * Other side → GND
   * Middle pin → A0
3. Opened: `Examples → Basics → AnalogReadSerial`
4. Verified baud rate: 9600 bps


---


# Part 3 – LED with Photoresistor (Night Light)

## Circuit

* 5V → Photoresistor
* Photoresistor → Node
* Node → A0
* Node → 10kΩ resistor → GND

This forms a voltage divider.


---

# Part 4 – LED Dimmer Using PWM

## PWM Concept

PWM simulates an analog output by rapidly switching a digital signal ON and OFF. The brightness depends on the duty cycle.

We used:

```cpp
map(value, 0, 1023, 0, 255);
analogWrite(pin, value);
```
---

# Results

# Part 1 – Blinking an LED

The Blink program turns the LED ON for 1 second and OFF for 1 second, repeating this cycle continuously.

# Part 2 – Controlling LED with Potentiometer

## Modified Code to Control Blink Rate

```cpp
int sensorValue = 0;

void setup() {
  pinMode(13, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  sensorValue = analogRead(A0);
  Serial.println(sensorValue);

  digitalWrite(13, HIGH);
  delay(sensorValue);
  digitalWrite(13, LOW);
  delay(sensorValue);
}
```

# Part 3 – LED with Photoresistor (Night Light)

## Code with if-else Statement

```cpp
int lightValue = 0;

void setup() {
  pinMode(13, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  lightValue = analogRead(A0);

  if(lightValue < 500){
    digitalWrite(13, HIGH);
  }
  else{
    digitalWrite(13, LOW);
  }
}
```
## Observations

Minimum and maximum values observed ranged approximately from:

* Bright light: ~100–200
* Dark: ~800–1023

# Part 4 – LED Dimmer Using PWM

## PWM Code

```cpp
int sensorValue = 0;
int mappedValue = 0;

void setup() {
  pinMode(9, OUTPUT);
}

void loop() {
  sensorValue = analogRead(A0);
  mappedValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(9, mappedValue);
}
```

---

# Discussion

### **Discussion Question 1:**
**Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is, until the light is still blinking but appears to stay constantly illuminated. What is the value of your delay now? What field may this “persistence of vision” play a greater role in?**  

For this persistence of vision experiment, we reduced both delay values from 1000 ms to 10 ms by changing the delay time code from Part 1.

* Delay per state: 10 ms
* Total period: 20 ms
* Frequency: 50 Hz

At approximately 50 Hz, the LED appeared continuously illuminated due to persistence of vision.

Furthermore, persistence of vision plays a major role in gaming displays, movie screens, and LED displays. Rapid flashing at high frequency appears continuous to the human eye.

### **Discussion Question 2:**  
**What is the difference between an analog and a digital signal? In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal? What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?**  

Analog signals are continuous (smooth variations), whereas digital signals have discrete steps (typically 0 or 1).

Some real-world analog examples include temperature, time, light brightness, sound, and length. The two states of a digital signal are HIGH (1) and LOW (0).

As the potentiometer was rotated:

* Left → value near 0
* Right → value near 1023

This directly changed the loop delay time in milliseconds.

### **Discussion Question 3:**
**Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?**

The LED turns ON when light is blocked, and consequently turns OFF when light returns. This response is immediate because the microcontroller continuously checks the analog input and updates the output accordingly.

### **Discussion Question 4:**
**Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.**


As the potentiometer increased, the duty cycle increased. Additionally, frequency remained constant, and pulse width increased with brightness. The LED brightness appeared smooth and continuous rather than stepped. This demonstrates how PWM simulates an analog voltage without using a true digital-to-analog converter.

---

# Conclusion

This laboratory successfully demonstrated how a microcontroller functions as the central processing unit of an embedded system. Through practical implementation, we explored digital output control, analog input reading, conditional logic, and PWM signal generation. The experiment also reinforced the relationship between hardware and software and demonstrated how digital systems can interface with analog real-world signals. Overall, this lab provided foundational knowledge essential for future embedded systems and control applications.

