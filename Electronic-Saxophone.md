# Electronic Saxophone 

The goal of this project is to make a playable saxophone which allows you to practice without making great noises.
## Inspiration

The inspiration of this project is from a instrument obviously: saxophone, and the idea is to use the same fingering as saxophone.
![](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/Fingering+Chart+PG+1+WEB.jpg?raw=true)

## Materials

I used this toy saxophone to be the holder of my circuits.
![](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/61SRNvmQ4sL._AC_SL1500_.jpg?raw=true)
The original plan is to move away the existing buttons and install my buttons on the toy body, and use extension wires to connect them to the breadboard, and open some holes on the toy, hide the circuits inside it. Unfortunately, our school is closed due to the pandemic, I only have tapes instead. 
I've thinked about adding a LCD to the instrument, but then I realized that's not a good idea for players because they won't focus on their instruments when they are playing, and another reason is that I can't get enough components to connect the LCD to my project.

## Prototype
This is the prototype I made on Tinkercad:
![height = 50% width = 50%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/Screen%20Shot%202020-04-16%20at%203.21.23%20PM.png?raw=true)

## Code
`https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/Saxophone.ino`

## Circuit

* 1 - 220ohm resistor
* 1 - Green LED
* 5 - Button witches
* 1 - 10,000ohm potentiometer
* 1 - Passive buzzer
* 1 - Elegoo UNO R3
![width = 30% height = 30%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/buttons.jpg?raw=true)
![width = 30% height = 30%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/buzzer.jpg?raw=true)


## Final Product

Overall view
![width = 30% height = 30%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/overall.jpg?raw=true)

I use cans to create caps for each button to make them easier to press, and the LED on the left indicates the status of the instrument.
![width = 30% height = 30%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/buttons.jpg?raw=true)

The second part contains a passive buzzer and a potentiometer.
The passive buzzer is a speaker basically, and the potentiometer is the volume controller. Many saxophone players have the same problem, that is they want their instruments to be silent, but that's hard because of the structure. This volume controller would allow them to practice silently.
![width = 30% height = 30%](https://github.com/JeremyHeJian/Physical-Computing/blob/master/saxophone/buzzer.jpg?raw=true)


### Video
[Click](https://youtu.be/ZBj8qFAkomY)

## Issue and Next Steps
* First of all, due to the lack of components, I only added 5 buttons to the saxophone, which means, I can only play C4 D4 E4 F4 G4, 5 note, considering the fingering of FS4, the total notes of my saxophone is only 6, so I need to add  extra 8 buttons at least to complete an octave, and a overtone button to extend another octave. 
* Need to add another input method.
Unlike piano, wind instruments need both your hands and your mouth, so the saxophone need a mouthpiece to control the air flow, in my case, this electronic mouthpiece should be able to control the volume of the instrument. My original plan is to use a pressure sensor to detect the air flow from my mouth, but I don't have that, luckily, I have a DHT1 Temperature and Humidity Module, so I changed the plan to detect the humidity around the mouthpiece since the air flow from your mouth will contain a lot of water vapor and it works, when I blew the sensor, the humidity did increased, however, after doing some research, I found that's impossible to modify volume by code in Arduino Uno circuit. So, I might change the volume controlling component into a switch, by doing so, I can reduce the annoying extra tones in changing fingering, I would probably try photoresistor to achieve it.
* Change the buzzer

Change the passive buzzer into a microphone will help improve the tone, and its volume should be able to get controlled by other sensor. 



