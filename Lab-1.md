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
The first step was to connect all the sensors with Arduino Yun REV2 and make sure all the functioning as expected.

Once the module was working, we were able to upload data! We sent the data to ThingSpeak, and using some python, fetch the data from ThingSpeak and then send to adafruit. 

## At the beginning, We connect each sensor to Arduino and visualize the data on Adafruit.    

## 1 DHT Sensor
### Normal Temperature
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/NormalTemp.png) 
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/NormalTemp.jpg)

### High Temperature
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/HighTemp.png)
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/Higghtemp.jpg)

## 2 Light Sensor
### Regular Light
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/LightUncovered.jpg)
### Light Sensor covered by hand
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/LightCovered.jpg)
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/Light.png)

## 3 UV Sensor
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/UVDashboard.png)
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/UVLCD.jpg)

## 4 Dust Sensor
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/Dust.png)
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/DustLCD.jpg)


## Weather Station
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/WeatherStation2.png)

# Video
Light, Temperature and Weather Sensor Video  

# Circuit Diagrams    
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/CircuitDiagram.png)

# Evaluation and Discussion


# Conclusion 
