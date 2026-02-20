# Lab 4 – The Brain: Microcontrollers

### Group Members: Logen Dykes, Katelyn Grider

### Date Submitted: February 23, 2026

---

## Introduction

The purpose of this laboratory experiment was to introduce the fundamentals of microcontrollers using the Arduino platform. In this lab, we used the SparkFun RedBoard and the Arduino IDE to write and upload programs to control electronic components.

The experiment focused on blinking and timing control of an LED, reading analog inputs, converting analog signals to digital values, and using Pulse Width Modulation (PWM) to simulate analog output.

A microcontroller acts as the “brain” of an embedded system. By combining hardware (LEDs, resistors, potentiometers, photoresistors) with software (Arduino code), we observed how digital systems interact with real-world analog signals.

---

## Methods

### Equipment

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

## Part 1 – Blinking an LED

### Procedure

1. Connected the RedBoard to the computer via USB.
2. Selected **Tools → Board → Arduino Uno**.
3. Selected the correct COM port.
4. Opened: `File → Examples → Basics → Blink`
5. Uploaded the program.
6. Connected a 330 Ω resistor and an LED in series to Pin 13 and Ground.

---

### Major Program Sections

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

**Program Structure Explanation**

* **Declarations** – Define pin numbers and variables (if needed).
* **setup()** – Runs once at startup. Initializes pin 13 as an output.
* **loop()** – Runs repeatedly. Turns the LED on and off with delays.


---

## Part 2 – Controlling LED with Potentiometer

### Procedure

1. Kept LED circuit connected.
2. Connected potentiometer:

   * One side → 5V
   * Other side → GND
   * Middle pin → A0
3. Opened: `Examples → Basics → AnalogReadSerial`
4. Verified baud rate: 9600 bps


---


## Part 3 – LED with Photoresistor (Night Light)

### Circuit

* 5V → Photoresistor
* Photoresistor → Node
* Node → A0
* Node → 10kΩ resistor → GND

This forms a voltage divider.


---

## Part 4 – LED Dimmer Using PWM

### PWM Concept

PWM simulates an analog output by rapidly switching a digital signal ON and OFF. The brightness depends on the duty cycle.

We used:

```cpp
map(value, 0, 1023, 0, 255);
analogWrite(pin, value);
```
---

# Results

## Part 1 – Blinking an LED

The Blink program turns the LED ON for 1 second and OFF for 1 second, repeating this cycle continuously.

## Part 2 – Controlling LED with Potentiometer

### Modified Code to Control Blink Rate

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

## Part 3 – LED with Photoresistor (Night Light)

### Code with if-else Statement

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
### Observations

Minimum and maximum values observed ranged approximately from:

* Bright light: ~100–200
* Dark: ~800–1023

## Part 4 – LED Dimmer Using PWM

### PWM Code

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

### Discussion Question 1:

For this persistence of vision experiment, both delay values were reduced from 1000ms to 10ms in the Part 1 code. 

* Delay per state: 10 ms
* Total period: 20 ms
* Frequency: 50 Hz

$$
f = 1/T = 1/0.020s =50 Hz
$$

At approximately 50 Hz, the LED appeared continuously illuminated due to persistence of vision. At this frequency, the human eye can no longer distinguish the individual flashes and insteat pereives steady light. 

Persistence of vision plays a major role in fields such as video displays, gaming monitors, LED signage, and motuion picture projection, where rapidly changing images appear smooth and continuous to the viewer. 

### Discussion Question 2:  

Analog signals vary continuously and can take on any value within a range, producing smooth changes over time. In contrast, digital signals are discrete and represent information using distrnct levels. 

Examples of real-world analog signals include:
* Temperature
* Light intensity (brightness)
* Sound waves
* Length or position

A digital signal conveys two primary states:
* HIGH (1)
* LOW (0)

As the potentiometer was rotated, the analog input value changed from approcimately 0 (fully left) to approximately 1023 (fully right). Because this value was used to set the loop delay time, increasing the potentiometer position increased the delay between LED state changes. As a result, the Serial Monitor updated more slowly at higher delay values and more quickly at lower delay values. 

### Discussion Question 3:

The LED respones apperaed nearly immediate when the light was blocked and when it was restored; however, the response was not turely instantaneous. The microcontroller continusosuly samples the analog input inside the loop, so the LED state only updayes once per loop cycle. 

Small delays can occur due to:

* Analog-to-digutal conversion time 
* Program loop timeing 
* Minor fluctuations in the photoresist reading near the threshold 

Because the system lacks hysteresis, the LED may also exhibit slight flickering when the light level is close to the switching threshold. Overall, the respinse is fast enough to appear immdeiate to the human eye. 

### Discussion Question 4:

As the potentiometer increased, the  PWM duty cycle increased while the PWM frequency remained constant. The oscilloscope showed that the pulse width of the signal increased, meaning the signal stayed HIGH for a greater portion of each cycle. 

Because the average voltage delivered to the LED increases with duty cycle, the LED brightness increased smoothly as the potentiometer was turned. Although the output is digital, pulse width modulation allows the mucrocuntroller to sumulate an analog output without using a tube digital-to-analog converter. 

---

# Conclusion

This laboratory successfully demonstrated how a microcontroller functions as the central processing unit of an embedded system. Through hands-on implementation using the Arduino RedBoard, we explored digital output control by blinking an LED, analog input reading with a potentiometer and photoresist, contitional logic for automated control, and pulse width modulation (PWM) for LED dimming. The experiment also reinforced the relationship between hardware and software and illustrated how digital systems can effectively interface with analog real-world signals. Overall, this lab provided foundational knowledge essential for future embedded systems and control applications.

