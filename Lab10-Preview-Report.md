### Topics
* Motor controls with microcontrollers
* Compass sensors

### Motor controls with microcontrollers
* **introduction**

 There are many different types of motors such as DC motor, servo motor, stepper motors:

 * DC Motor Control:

   The first consideration is the motor’s nominal voltage. DC motor controllers tend to offer a voltage range. For example, if your motor operates at 3V nominal, you should not select a motor controller that can only control a motor between 6V and 9V. 

    Next consideration is the continuous currentthe controller will need to supply.You need to find a motor controller that will provide current equal to or above the motor’s continuous current consumption under load. Should you choose a 5A motor controller for a 3A motor, the motors will only take as much current as they require. On the other hand, a 5A motors is likely to burn a 3A motor controller. Note that when a motor needs to produce more torque (for example going up an incline), it requires more current. Choosing a motor controller with built-in over current and thermal protection is a very good choice.

    Control method is another important consideration. Using a microcontroller, check to see which pin types you have available and which motors are viable for you to choose. If your microcontroller has serial communication pins, you can choose a serial motor controller; for PWM, you will likely need one PWM channel per motor.

 * Servo Motor Control:

   Since standard hobbyist servo motors are meant to use specific voltages (for peak efficiency), most operate at 4.8V to 6V, and their current consumption is similar, the steps for the selection are somewhat simplified.

   1. Choose the control method. Some servo motor controllers allow you to control the servo’s position manually using a dial/switch/buttons, while others communicate using UART (serial) commands or other means.

   2. Determine the number of servos to be controlled . Servo controllers can control many servos (usually 8, 16, 32, 64 and up). You can certainly select a servo motor controller capable of controlling more servos than you will need.

   3. As with DC motor controllers, the control method is an important consideration.

   
   
 