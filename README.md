# Smart Traffic Controller with Emergency Override

# Overview
This project implements an intelligent traffic light control system using Arduino UNO. The system operates in normal timed mode and provides an emergency override feature to prioritize emergency vehicles. It demonstrates real-time control logic using a finite state machine approach.

# Features
- Automatic traffic signal sequencing using timer logic  
- Emergency override using push-button input  
- Real-time state switching  
- Safe transition between normal and emergency modes  
- Designed using embedded control principles  

# System States
The controller operates in two main states:

- NORMAL_TRAFFIC – Regular traffic light sequencing  
- EMERGENCY_OVERRIDE – Forces green signal for priority lane  

# Components Used
- Arduino UNO  
- Red, Yellow, Green LEDs  
- Push Button (Emergency Trigger)  
- 220Ω Resistors  

# Working Principle
1. In normal mode, traffic lights cycle using predefined timing.  
2. When the emergency button is pressed, the system immediately switches to override mode.  
3. Green signal is forced ON to allow emergency vehicle passage.  
4. System can be extended to safely return to normal operation.

# Simulation
Designed and tested using Wokwi simulator.

# Wokwi Link: https://wokwi.com/projects/457017318349780993)

# Code
The complete Arduino sketch is available in this repository.

# Applications
- Smart traffic management systems  
- Emergency vehicle prioritization  
- Embedded control system learning  
- Real-time automation projects  

# Author
Jyothi J B
