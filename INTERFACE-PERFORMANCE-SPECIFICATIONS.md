# Sub-systems Identified
1. Balancing and Movement
2. Obstacle detection and taking action

  Balancing | Movement | Obstacle detection and taking action
  |---------------|----------|---------------|
  |Material interaction|√|-|
  |Data interaction|√|√|
  |Spatial interaction|√|-|

  Movement | Balancing | Obstacle detection and taking action
  |---------------|----------|---------------|
  |Material interaction|√|-|
  |Data interaction|√|√|
  |Spatial interaction|√|-|
  
   Obstacle detection and taking action|Balancing  movement
  |---------------|---------------|
  |Material interaction|√|
  |Data interaction|√|
  |Spatial interaction|√|

Balancing | Movement|Obstacle detection and taking action
  |--------|-------|---|
  |Material interaction|Specificatons:<br/>Balancing and movement takes place with the help of wheels.| |
  |Data interaction|Send information regarding the angular velocity.|Send the information when obstacle is detected 1m far from machine to <br/>1.The arduino <br/>2.The buzzer(digital)|
  |Spatial interaction|2 degrees of freedom (1 is linear motion and the other is a rotation motion of the machine)| |

  Obstacle detection and taking action|Balancing| movement
   |-------|--------|---|
  |Material interaction|Specificatons:<br/>1.The ultrasonic sensor is placed at the base.<br/> 2. The buzzer is placed at the top of the machine. |Specificatons:<br/>1.The ultrasonic sensor is placed at the base.<br/> 2. The buzzer is placed at the top of the machine.|
  |Data interaction|Send the information regarding the angular velocity | When obstacle is detected 1m far from machine to <br/>1.The arduino <br/>2.The buzzer(digital)|
  |Spatial interaction|2 degrees of freedom (1 is linear motion and the other is a rotation motion of the machine)| |

Movement|Balancing| Obstacle detection and taking action
   |-------|--------|---|
  |Material interaction|Specificatons:<br/>Balancing and movement takes place with the help of wheels. |Specificatons:<br/>1.The ultrasonic sensor is placed at the base.<br/> 2. The buzzer is placed at the top of the machine.|
  |Data interaction|Send the information when obstacle is detected 1m far from machine to <br/>1.The arduino <br/>2.The buzzer(digital)| |
  |Spatial interaction|2 degrees of freedom (1 is linear motion and the other is a rotation motion of the machine)| |



  
