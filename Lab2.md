# Introduction 

This is the wiki for Lab 2 for IOT Team 3.

Lab 2 goal is to send the Arduino data to the io.adafruit.com website. we Will upload various sensor data to the website so it can be visualized beautifully. It is also to display a warning message on the LCD whenever a sensor identifies critical data. and also UI has on/off button to choose whether data may transfer or not.

# Hardware Used
Arduino Yun RAV2 with board and usb connection to a laptop  
LCD Display  
Dust Sensor  
Light Sensor
Barometer sensor
Pulse Sensor
Temperature Sensor  

# Software Used
Arduino IO  
Python  
IO.adafruit.com  
ThingSpeak.com
  
# Workflow and Methods 
The first step was to connect all the sensors with Arduino Yun REV2 and make sure all sensors are functioning as expected.

Once the module was working, we were able to upload data to ThingSpeak, and using some python script, fetch the data from ThingSpeak and then send to adafruit for visualization. after this we used on/off switch to either transfer or off transmit the data.
## on/off UI
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/UI_sc1.png) 

## 1 Dust Sensor
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/Dust.png)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/DustLCD.jpg)

## 2 Temperature sensor
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/Hightemp.jpg) 

## 3 Light Sensor
### Regular Light
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/LightUncovered.jpg)
### Light Sensor covered by hand
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/LightCovered.jpg)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/Light.png)

## Temperature and Humidity Station
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/temp_humidity.png)

## Pressure and Light Sensor
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/pressure_light.png)

## Concentration and Beat Sensor
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/concentration_beat.png)

## Circuit Diagram Images:
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_1.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_2.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_3.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_4.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_5.JPG)
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/ckt_6.JPG)

# Video
Light, Temperature and Weather Sensor Video  
https://youtu.be/LRNOWx4hgHE

# Circuit Diagrams    
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/CircuitDiagram.png)

# All Charts
![](https://github.com/hbyadav/IOT/blob/master/Lab2/Documents/all-chart.png)

# Conclusion 
With the help of this assignment, we are able to learn how to do followings:

1. Connect barometer sensor to Arduino.
2. Connect dust sensor to Arduino.
3. Connect light sensor to Arduino.
4. Connect temperature sensor to Arduino.
5. Connect UV sensor to Arduino.
6. Connect heart beat sensor to Arduino.
7. Display data collected from sensors on LCD.
8. connect LED to indicate the sensor data(alert).
9. Connect wifi module to Arduino.
10. Upload data received from sensor to ThinkSpeak.
11. Upload data received from sensor to io.adafruit.com for visualization purpose.
12. Turn on/off data transfer.
