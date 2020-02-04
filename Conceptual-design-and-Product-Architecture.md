# Conceptual Design and Product Architecture
## 2.1 Establishing Functions
sl.no|Functions
|----|----------|
|1.|Balance the object kept on it|
|2.|Balance on inclined surfaces|
|3.|Sense the obstacles and stop itself|
|4.|Move in all directions|
|5.|Indicate the speed of the robot|
|6.|Controlling the speed of robot|
|7.|Indicate the on/off state of the robot|
|8.|Able to move on humps |
### 2.2 Function tree
                                          Self balancing robot

 Balancing                                                                                                             
* Balance the object kept on it                     
* Balancing on the inclined surface        
* Balance and move forward if their is hump
* Balance on all type of surfaces

 Display  
 * Display the speed of robot
 * Display the weight of object kept on it

 Indications
*  Sense the obstacle
*  On/off state of the robot

Casing

2.3.1 # Sub Systems
1. Balancing the robot
2. Indications
3. Display

2.4# Establising Means-Morphological Chart

slno|Functions|Mean 1|Mean 2|Mean 3|Mean 4
|---|-----------------|---------------------------------------|-------------------------------------|-------------------|--------------------------|
|1.|Balancing|![accelerometer](http://i.ebayimg.com/images/i/310508944191-0-1/s-l1000.jpg)(accelerometer)|![gyro sensor](https://4.imimg.com/data4/SM/NA/MY-23669504/gy-521-mpu-6050-module-3axis-analoggyro-sensors-500x500.jpg)(gyro sensor)|  |  |
|2.|Sensing|![infrared sensor](https://tse4.mm.bing.net/th?id=OIP.yoJh67NjIdJh1lgkZsNQPAHaGK&pid=Api&P=0&w=182&h=153)(infrared sensor)|![proximity sensor](https://tse3.mm.bing.net/th?id=OIP.4EJ0pFHB6orzsREcqHH-oAHaF2&pid=Api&P=0&w=196&h=156)(proximity sensor|![ultrasonic sensor](http://cdn.instructables.com/F90/JYNW/H7UR7RCS/F90JYNWH7UR7RCS.RECT2100.jpg)(ultrasonic sensor|![photoelectric sensor](http://i.ebayimg.com/images/i/251609690366-0-1/s-l1000.jpg)(photoelelectric sensor)|
|3.|Display|![led screen display](https://i.ytimg.com/vi/Q9_2QDnT3Hs/maxresdefault.jpg)(led screen display)|![speedometer](https://tse2.mm.bing.net/th?id=OIP.uBSlcsvM1bcadTT1arLVBQHaHa&pid=Api&P=0&w=300&h=300)(speedometer)|![Touch Screen](https://s.shld.net/is/image/Sears/s_EOD_touch_hero_052115-qm-wid-eq-1500-amp-qlt-eq-90,0-amp-resMode-eq-sharp-amp-op_usm-eq-0.9,0.5,0,0,-amp-jpegSize-eq-100-amp-bgc-eq-ffffff)[Touch Screen]|
|4.|Movement|![zero rotaion wheel](https://ae01.alicdn.com/kf/HTB14EhhSFXXXXa6XXXXq6xXFXXXk/1-pc-Rubber-Durable-360-Degrees-Rotating-Rolling-Swivel-Wheel-Casters-Office-Computer-Chair-Castors-Threaded.jpg)(zero rotation wheel)|![hoverboard](https://tse1.mm.bing.net/th?id=OIP.dcMIA9hUYHjyjlqGpwwHmAHaHa&pid=Api&P=0&w=300&h=300)(hoverboard)|![wheel](https://tse1.mm.bing.net/th?id=OIP.IqQXOv4Qz9K6m57whqvwtwHaHa&pid=Api&P=0&w=300&h=300) (wheel)| |
