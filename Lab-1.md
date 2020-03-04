# Introduction 

This is the wiki for Lab 1 for IOT Team 3.

Lab 1 goal is to send the Arduino data to the io.adafruit.com website. we Will upload various sensor data to the website so it can be visualized beautifully. It is also to display a warning message on the LCD whenever a sensor identifies critical data.

# Hardware Used
Arduino Yun RAV2 with board and usb connection to a laptop  
LCD Display  
Dust Sensor  
Light Sensor  
UV Sensor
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

Once the module was working, we were able to upload data to ThingSpeak, and using some python script, fetch the data from ThingSpeak and then send to adafruit for visualization.

## 1 DHT Sensor
### Normal Temperature
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/NormalTemp.png) 
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/NormalTemp.jpg)

### High Temperature
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/HighTemp.png)
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/Higghtemp.jpg)

## 2 Light Sensor
### Regular Light
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/LightUncovered.jpg)
### Light Sensor covered by hand
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/LightCovered.jpg)
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/Light.png)

## 3 UV Sensor
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/UVDashboard.png)
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/UVLCD.jpg)

## 4 Dust Sensor
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/Dust.png)
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/DustLCD.jpg)


## Weather Station
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/WeatherStation2.png)

# Video
Light, Temperature and Weather Sensor Video  

# Circuit Diagrams    
![](https://github.com/hbyadav/IOT/blob/master/Lab1/Documents/CircuitDiagram.png)

# Evaluation and Discussion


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
