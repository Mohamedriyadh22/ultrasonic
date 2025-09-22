Ultrasonic Sensor 
 
Project Description :
This project uses the HC-SR04 ultrasonic sensor with an Arduino Uno to measure the distance between the sensor and an object in front of it.

Requirements :
- Arduino Uno  
- HC-SR04 ultrasonic sensor  
- Jumper wires  
- USB cable  

Wiring :
- VCC → 5V  
- GND → GND  
- Trig → Pin 9  
- Echo → Pin 10  

How It Works :
1. Arduino sends a trigger signal to the sensor.  
2. The sensor emits an ultrasonic wave.  
3. When the wave hits an object, it bounces back and is received by the Echo pin.  
4. The Arduino calculates the distance
