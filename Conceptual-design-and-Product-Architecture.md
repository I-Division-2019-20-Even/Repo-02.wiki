# Conceptual Design and Product Architecture
## 2.1 Establishing Functions
sl.no|Functions
|----|----------|
|1.|balance the object kept on it|
|2.|balance on inclined surfaces|
|3.|sense the obstacles and stop itself|
|4.|move in all directions|
|5.|indicate the speed of the robot|
|6.|controlling the speed of robot|
|7.|indicate the on/off state of the robot|
|8.|able to move on humps |
### 2.2 Function tree
                                          Self balancing robot

 balancing                                                                                                             
* balance the object kept on it                     
*  balancing on the inclined surface        
* balance and move forward if their is hump
* balance on all type of surfaces

 display  
 * display the speed of robot
 * display the weight of object kept on it

 indications
 *  sense the obstacle
*   on/off state of the robot

casing

2.3.1 # Sub Systems
1. balancing the robot
2.indications
3.display

2.4# Establising Means-Morphological Chart

slno|Functions|Mean 1|Mean 2|Mean 3|Mean 4
|---|-----------------|---------------------------------------|-------------------------------------|-------------------|--------------------------|
|1.|balancing|![accelerometer](http://i.ebayimg.com/images/i/310508944191-0-1/s-l1000.jpg)(accelerometer)|![gyro sensor](https://4.imimg.com/data4/SM/NA/MY-23669504/gy-521-mpu-6050-module-3axis-analoggyro-sensors-500x500.jpg)(gyro sensor)|  |  |
|2.|sensing|![infrared sensor](https://tse4.mm.bing.net/th?id=OIP.yoJh67NjIdJh1lgkZsNQPAHaGK&pid=Api&P=0&w=182&h=153)(infrared sensor)|![proximity sensor](https://tse3.mm.bing.net/th?id=OIP.4EJ0pFHB6orzsREcqHH-oAHaF2&pid=Api&P=0&w=196&h=156)(proximity sensor|![ultrasonic sensor](http://cdn.instructables.com/F90/JYNW/H7UR7RCS/F90JYNWH7UR7RCS.RECT2100.jpg)(ultrasonic sensor|![photoelectric sensor](http://i.ebayimg.com/images/i/251609690366-0-1/s-l1000.jpg)(photoelelectric sensor)|
|3.|display|![led screen display](https://i.ytimg.com/vi/Q9_2QDnT3Hs/maxresdefault.jpg)(led screen display)|![speedometer](https://tse2.mm.bing.net/th?id=OIP.uBSlcsvM1bcadTT1arLVBQHaHa&pid=Api&P=0&w=300&h=300)(speedometer)|![electronic weighing machine](http://cdn.shopclues.com/images/thumbnails/38770/320/320/901572257838841874552552ElectronicKitchenScaleSf40013699968511426774386143316926914587361071465373237.jpg)(electronic weighing machine)|
|4.|Movement|![zero rotaion wheel](https://ae01.alicdn.com/kf/HTB14EhhSFXXXXa6XXXXq6xXFXXXk/1-pc-Rubber-Durable-360-Degrees-Rotating-Rolling-Swivel-Wheel-Casters-Office-Computer-Chair-Castors-Threaded.jpg)(zero rotation wheel)|![hoverboard](https://tse1.mm.bing.net/th?id=OIP.dcMIA9hUYHjyjlqGpwwHmAHaHa&pid=Api&P=0&w=300&h=300)(hoverboard)|![wheel](https://tse1.mm.bing.net/th?id=OIP.IqQXOv4Qz9K6m57whqvwtwHaHa&pid=Api&P=0&w=300&h=300) (wheel)| |
