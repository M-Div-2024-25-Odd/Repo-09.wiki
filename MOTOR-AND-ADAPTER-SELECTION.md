## MOTOR SELECTION
**DC Motor for Conveyer Belt**

Density of nylon rod =1.15x10^3 kg/m^3

Volume = pi x r^2 x h

              = 3.142 x (0.01)^2 x 0.2 x 10^3

              = 62.84 x 10^-2 m^3


Mass= Density x volume

          = 1.15x10^3 x 62.84 x 10^-2

          = 72.366 x 10^-2 kg


Force = Mass x g x u      				  (u is coefficient of friction between nylon rod and cloth, 0.4)

           = 72.366 x 10^-2 x 9.8 x 0.4 x 10^-2

           = 283.6467 x 10^-2 N
 

Torque = Force x r x FoS                                ( r = radial distance from center to point of rotation , FoS = factor of safety = 1.5) 

             = 283.6467 x 10^-2 x 0.1 x 1.5

	     =4.25512 Nm

Conclusion : From the resulting Torque , a DC motor of 45 rpm is suitable for conveyer belt.



**DC Motor for Rack and Pinion**

Density of ABS plastic =1050 kg/m^3

Volume = pi x r^2 x h + l x b x h

              = 3.142 x (0.02)^2 x 1.3 x 10^-2+0.23*0.012*0.015

              = 5.773 x 10^-2 m^3


Mass= Density x volume

          = 5.773x10^-5 x 1.05x 10^3

          = 6.06165 x 10^-2 kg



Force = Mass x g x u      				  (u is coefficient of friction between nylon rod and cloth, 0.3)

           = 6.06165 x 10^-2 x 9.8 x 0.3 x 10^4

           = 17.821 x 10^-2 N

 
Torque = Force x r x FoS                                ( r = radial distance from center to point of rotation , FoS = factor of safety = 1.5) 

             = 17.821  x 0.02 x 1.5

	     =5.3Nm

Conclusion : From the resulting Torque , a DC motor of 30 rpm is suitable for Rack and pinion.



**Servo motor for hinge**

Density of iron =7.8x10^3 kg/m^3


Volume = l*w + l*h

              = 0.075 x 0.003 + 0.0762*0.0254

              = 2.16x 10^-5 m^3


Mass= Density x volume

          = 7.8x10^3 x 2.16 x 10^-5

          = 16.848 x 10^-2 kg


Force = Mass x g x u      				  (u is coefficient of friction between nylon rod and cloth, 0.4)

           = 16.848x 10^-2 x 9.8 x 0.4 x 10^4

           = 66.04416x 10^2 N
 


Torque = Force x r x FoS                                ( r = radial distance from center to point of rotation , FoS = factor of safety = 1.5) 

             = 66.04416 x 0.0254 x 1.5

	     =2.5162 Nm

Conclusion : From the resulting Torque , a Servo motor of 60 rpm is suitable for servo.


## BATTERY SELECTION

Requirement : 2 DC Motor and 1 Servo Motor

              2*300 mA = 600mA @ 12V

              1*650 mA = 650mA @ 5V


After considering Factor of Safety

          600mA * 1.2 @ 12V = 750 mA @ 12V

          650mA * 1.2 @ 5V = 780 mA @ 5V

Chosen Adapter for DC Motor = 12V @ 2 A

Chosen Adapter for Servo Motor = 5V @ 2 A


