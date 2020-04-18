# Balancing Robot
## 3D Model
![Annotation 2020-03-05 112522final](https://user-images.githubusercontent.com/60034283/75952267-4d3ad380-5ed4-11ea-99d8-1a7cba40cd10.png)


## Circuit Diagram

![chrome_pgLupRUWxF](https://user-images.githubusercontent.com/60070453/75848327-e51ebb80-5e07-11ea-8cb7-b988f091fa69.png)

## Flowchart
## Bill of materials

Sl. No.|Part Name|Material with which the part is made up of|Secifications of the part|Quantity required|Fabrication process if needed
|----|------------|--------------------------------|-----------------------------------------------|---------|-----------------------------------|
|1.|Containers|High density foam sheet|Tough, high strength|5|Cutting and Bending, Laser cutting|
|2.|Wheels|Rubber and plastic|6X3cm|2||
|3.|Micro controller|Arduino Mega 2560|AT2560|1||
|4.|Gyrosensor and accelerometer module||MPU6050 GY521|1||
|5.|Breadboard||GY12|1||
|6.|Stepper motor||Nema 17 2phase, 4wire stepper motor|2||
|7.|Stepper motor driver||A4988|2||
|8.|Micro controller|Arduino Mega 2560|AT2560|1||
|9.|Breadboard||GY12|1||
|10.|Ultrasonic sensor module||HC-SR04|1||
|11.|Buzzer||AT-1224-TWT-5V-2-R Audio Indicator Transducer Electromagnetic 5Vp-p 40mA Pin 3Vp-p 1900Hz to 2900Hz Through Hole|1||

## About the sensor MPU6050
The MPU-60X0 is the world’s first integrated 6-axis MotionTracking device that combines a 3-axis gyroscope, 3-axis accelerometer, 
and a Digital Motion Processor all in a small 4x4x0.9mm package.  With its dedicated I2C sensor bus, it directly accepts inputs
from an external 3-axis compass to provide a complete 9-axis output.It contains 16-bits output channels. So we can get the measurement as a 16 bit value. 

The gyroscope measures rotational velocity or rate of change of the angular position over time, along the X, Y and Z axis. 
The outputs of the gyroscope are in degrees per second, so in order to get the angular position we just need to integrate the angular velocity.
It measures gravitational acceleration, which can be obtained by using trigonometry math.

So, if we fuse, or combine the accelerometer and gyroscope data we can get very accurate information about the sensor orientation.

![IMG-20200304-WA0016](https://user-images.githubusercontent.com/60070453/75935826-62007280-5ea6-11ea-838d-3a460a5b08c8.jpg)

By setting the FS_SEL value as shown above we can select the range which means the maximum range you can measure. In case 1 we can measure from -250deg/s to
+250deg/s and from -2g to +2g.

As shown above if we take case 1, Sensitivity Scale Factor becomes 131 which means angular velocity of 1 deg/sec is given as 131 in gyro sensor.
Therefore angular velocity (deg/sec)can be obtained by dividing sensitivity scale factor (in case 1 131). 

Same method can be applied to the accelerometer.Here Sensitivity Scale Factor becomes 16384 which means 1g is given as 16384 in accelerometer.
 The code to configure register (1B and 1C) is shown below.
By dividing these raw values from Sensitivity Scale Factor (131) we can obtain angular velocity with respect to each axis.

## Motor sizing

radius of wheel=3cm

weight of wheel and motor=1.5kg

Torque=F*r

      =4.5kg-cm

Safe Torque=torque*factor of safety

           =4.5*1.5

           =6.75

Torque=6.75/2

      =3.37kg-cm

Since the torque is 3.37kg-cm, we dont get 3.37kg-cm torque motor is unavailable in market.Thus we go for 2kg-cm torque motor which gives the equivalent torque as 3.37kg-cm. 
 
# 3D-Models
[zip folder](https://github.com/I-Division-2019-20-Even/Repo-02.git)