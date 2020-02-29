# Introduction
We used Node RED to create a temperature converter, and Node Red and an Arduino to simulate a traffic light

# Objectives
Build a flow on Node RED to convert temperature from Celsius to Fahrenheit. Build a flow on Node RED to control LED lights from an Arduino.

# Methods and Workflow
1. Write a function that converts Celsius temperature to Fahrenheit.   
![](https://github.com/sflcoder/IoT/blob/master/ICP-7/Documents/ConverterFunction.png)
1. Connect the temperature converter node to openweathermap for current temperatures. 
![](https://github.com/sflcoder/IoT/blob/master/ICP-7/Documents/FlowDiagram.png)
![](https://github.com/sflcoder/IoT/blob/master/ICP-7/Documents/Output.png) 
1. Write a function to switch LED lights from green to yellow to red.
 ![](https://github.com/sflcoder/IoT/blob/master/ICP-7/Documents/Toggle%20output%20on%20input.png)
1. Use a switch and the function node to control the Arduino. 
![](https://github.com/sflcoder/IoT/blob/master/ICP-7/Documents/FlowDiagram.png)
![](https://github.com/hbyadav/IOT/blob/master/ICP6/Documents/image1.jpg)
![](https://github.com/hbyadav/IOT/blob/master/ICP6/Documents/image2.jpg)
![](https://github.com/hbyadav/IOT/blob/master/ICP6/Documents/image3.jpg)
![](https://github.com/hbyadav/IOT/blob/master/ICP6/Documents/image4.jpg)
# Circuit Diagrams
![](https://github.com/sflcoder/IoT/blob/master/ICP-7/Documents/CircuitDiagram.png)

# Videos
Celsius to Fahrenheit   
Traffic signals   
https://youtu.be/GCKcJZuIm3g

# Parameters
We set the pin number and COM number on Arduino output node to control LED.

# Evaluation & Discussion
Most of our time was spent figuring out how to write the traffic light code and how to upload the code to the Node RED website.

# Conclusion
We were able to make a temperature converter and a flow to control LED lights.

