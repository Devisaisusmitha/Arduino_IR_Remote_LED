# IR Remote Controlled LED using Arduino Uno

A simple Arduino project that uses an IR receiver module to detect signals from an IR remote. When IR radiation is detected, an LED blinks for 1 second.

### **Demo**
![Circuit Diagram](ir_remote_led.png)

### **How It Works**
The IR sensor module outputs `LOW` when it detects IR radiation from a remote. 

1. Arduino continuously reads the digital signal from the IR sensor on pin D3 using `digitalRead()`
2. When no signal is present, the sensor outputs `HIGH`
3. When you press any button on an IR remote, the sensor detects it and outputs `LOW`
4. The Arduino then turns ON the LED connected to pin D7 for 1 second, then OFF for 1 second
5. The sensor state is also printed to Serial Monitor for debugging

### **Components Required**
| Component | Quantity |
| --- | --- |
| Arduino Uno R3 | 1 |
| IR Receiver Module (TSOP1838) | 1 |
| Red LED | 1 |
| 220Ω Resistor | 1 |
| IR Remote | 1 |
| Breadboard + Jumper Wires | - |

### **Circuit Connections**
| Component | Arduino Pin |
| --- | --- |
| IR Sensor VCC | 5V |
| IR Sensor GND | GND |
| IR Sensor OUT | D3 |
| LED + | D7 via 220Ω |
| LED - | GND |

### **Code**
File: `IR_LED.ino`

