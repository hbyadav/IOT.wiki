# Introduction 

This is the wiki for Lab 1 for team 2 IoT.

Lab 1 goal is to send the Arduino data to the io.adafruit.com website. Will upload various sensor data to the website so it can be displayed nicely. It is also to display a warning message on the LCD whenever a sensor identifies dangerous data.

# Hardware Used
Aduino Uno with board and usb connection to a laptop  
LCD Display  
Esp8266-01 wifi module  
Dust Sensor  
Light Sensor  
UV Sensor  
Temperature Sensor  

# Software Used
Arduino IO  
Python  
IO.adafruit.com  
thingspeak.com
  
# Workflow and Methods 
The first step was to get the wifi module working. This was a challenge, as the module was not very stable. We tried different ways to fix the issue and finally it can work properly. 

Once the module was working, we were able to upload data! We sent the data to thingspeak, and using some python, fetch the data from thingspeak and then send to adafruit. 

## At the beginning, We connect each sensor to Arduino and visualize the data on Adafruit.    

## 1 DHT Sensor
### Normal Temprature
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/NormalTemp.png) 
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/NormalTemp.jpg)

### High Temprature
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
Temperature Video  
https://youtu.be/hFQ1O4iWkIw
Light Video  
https://youtu.be/pc7hAIbi03I  
Weather Station  
https://youtu.be/Kqu2jLuD5gQ

# Circuit Diagrams    
![](https://github.com/sflcoder/IoT/blob/master/Lab-1/Documents/CircuitDiagram.png)

# Evaluation and Discussion
Most of the time spent was in trying to get our Wifi module to work properly and passing data form thingspeak to Adafruit. Due to time constraints, we were not able work much on the MIT part. Our focus was on getting sensor data successfully uploaded to Adafruit and visualize it.

# Conclusion 
Overall, the assignment was a success. Some parts were incomplete, but this was partially due to some issues outside of our control. When the Wifi module would randomly stop working, we would have to spend extra time just to get it to work again, costing us time we could have spent elsewhere.