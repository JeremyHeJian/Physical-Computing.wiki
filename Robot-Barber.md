# Robot Barber 

The goal of this project is to make a helping robot which can trim your hair, or not.
## Inspiration

The inspiration of this project is from the stay at home order. During this special period, barber shops are not allowed to open, so  I really want some assistance for my hair, and a barber robot sounds a good idea.
## Materials

I used a camera tripod to be the body of my robot, and a trimmer to be the head, and the main component of my robot. The arms were made by cardboards.


## Prototype
This is the prototype I made on Tinkercad:
![height = 50% width = 50%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/Barber/Screen%20Shot%202020-05-06%20at%2010.42.34%20AM.png?raw=true)

## Code
`https://github.com/JeremyHeJian/Physical-Computing/blob/master/Potentiometor_Servo.ino`
`https://github.com/JeremyHeJian/Physical-Computing/blob/master/serVO_3rd.ino`
`https://github.com/JeremyHeJian/Physical-Computing/blob/master/servoProject.ino`
`https://github.com/JeremyHeJian/Physical-Computing/blob/master/newServoProject.ino`

The final code I applied is the first one, it used a potentiometor to control the direction of the servo motor, but the original idea is to use button switch to adjust the rotating speed and the potentiometor for the angle, however, it seemed that the button switch didn't work with the servo.  


## Circuit

* 1 - Potentiometor
* 1 - Servo motor
* 5 - Small Breadboard
* 1 - Elegoo UNO R3
* 1 - Arduino Shield


## Final Product

Overall view
![](https://github.com/JeremyHeJian/Physical-Computing/blob/master/Barber/Screen%20Shot%202020-05-06%20at%2010.53.27%20AM.png?raw=true)
I used a lot of tapes to connect my components since I can't 3D print.
The final product didn't reach my expectation, I think the main problem is that the torque of SG90 is not big enough for a trimmer.


### Video
[Click](https://youtu.be/_2KkJzSBQmE)

## Issue and Next Steps
* First, the button switch cannot switch modes like the emotion LED project.
* Need to add another input method.
Need one more servo to allow the robot move in both X & Y axis.
* Update the appearance.

## 3D print component
![](https://github.com/JeremyHeJian/Physical-Computing/blob/master/Barber/Screen%20Shot%202020-05-06%20at%208.33.27%20AM.png?raw=true)
![](https://github.com/JeremyHeJian/Physical-Computing/blob/master/Barber/Screen%20Shot%202020-05-06%20at%208.33.32%20AM.png?raw=true)
I created a socket for the servo, since it's too small, now I'm using two camera quick release plates and tapes to connect it to the camera tripod, by using this socket, I can directly install the servo into it and install it to the quick release plate, which allows me to install it to the tripod.



