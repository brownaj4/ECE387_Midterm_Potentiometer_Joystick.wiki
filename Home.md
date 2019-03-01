_**ECE 387 Midterm Project Potetiometer: Joystick**_

**Introduction:**
My goal was to design and build a project with a potentiometer. The potentiometer I decided to use was a joystick as it is incredibly useful for taking in physical input and displaying linear motion on a screen. I decided to implement it with a Raspberry Pi 3 and have the Raspberry map the motion of the joystick using Python. 

**Description:**
A potentiometer is a variable resistance that allows for the voltage across the resistance to be read as an input. A joystick is just a 2 axis variable resistance allowing for an X and Y axis voltages to be read as separate values. Arduinos have a 10 bit ADC so it is able to represent each voltage level from 0 - 3.3V as a number from 0 - 1023.

**Implementation:**
Unfortunately, the Raspberry Pi 3 is not capable of reading analog signals so I decided to use an Arduino to act as the ADC for the system. By using the standard Firmata code that comes with the IDE for Arduino, I could give the Raspberry Pi full control over all the inputs and outputs of the Arduino through the USB port. The Raspberry Pi then ran a Python script that used a Pygame GUI to display a black dot that could be moved around by the joystick. The user also as the option between three preset sensitivities that change the magnitude of the movement.

**How to Replicate:**
Items needed - Raspberry Pi 3, Arduino, joystick potentiometer, jumper cables (male to female), USB between Arduino and Raspberry Pi
 
Arduino set up - Use the Standard Firmata code found in the Arduino IDE Examples (files > examples > Firmata > Standard Firmata). Finally, compile and upload to Arduino and connect to Raspberry Pi

Raspberry Pi set up - Run the following commands 
$sudo apt-get install python-pip python-serial
$sudo pip install pyfirmata
The included code has the initializing lines for connecting the two boards.

Demo:
https://youtu.be/QNk_voQ9I3Y

Citation:
Pygame
Arduino Firmata Example
