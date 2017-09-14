# ln298

The h-bridge the controls two motors with speed control. 

## Library

This [Arduino library](https://github.com/UFMG-Autobotz/VSS-Soccer/tree/master/L298n) was designed specifically to handle the ln298 IC, but it will probably work in similar ICs.  
 
**The enable pins must be PWM pins.**

 Signals | ln298 PIN | 
| ------- | ------------ |
| EN1 |                ~6 |   
| IN1 |                5 |   
| IN2 |                7 |   
| IN3 |                2 |   
| IN4 |                4 |   
| EN2 |                ~3 |        

## Links

[Datasheet](https://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf)