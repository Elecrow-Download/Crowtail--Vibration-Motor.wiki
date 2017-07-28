This is a mini vibration motor suitable as a non-audible indicator. When the input is HIGH, the motor will vibrate just like your cell phone on silent mode.

![](https://www.elecrow.com/wiki/images/thumb/6/61/Crowtail-_Vibration_Motor.JPG/400px-Crowtail-_Vibration_Motor.JPG)

Feature:

Crowtail compatible.

Low power consumption.

High reliability.

Specification：

Item	Min	Typical	Max	Unit

Voltage	3.0	5.0	5.5	V

Control Mode	Logic Level
                (When Logic HIGH, the motor is ON. When LOW, the motor is OFF.)


Rated speed	9000	rpm

Usage:

Here is an example showing hoe to turn on the vibration motor.

1. Plug it onto the Digital port 5 of Crowtail-base Shield using a crowtail cable.

2. Plug the crowtail- base shield onto Arduino.

3. Connect Arduino to PC by using a USB cable.

![](https://www.elecrow.com/wiki/images/thumb/c/cb/Vibration.jpg/600px-Vibration.jpg)

4. Copy and paste code below to a new Arduino sketch, and upload it to your Arduino.

int MoPin = 5;    // vibrator connected to digital pin 5
void setup()  { 
 pinMode( MoPin, OUTPUT );
}  
void loop()  {  
   digitalWrite(MoPin, HIGH);         
   delay(1000);                           
   digitalWrite(MoPin, LOW);         
   delay(1000); 
}

5. When you upload the code complete, you can see the vibrate motor vibrate at one second intervals.

![](https://www.elecrow.com/wiki/images/thumb/a/ae/Vibration_Motor_result.jpg/500px-Vibration_Motor_result.jpg)



