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

 * Stepper Motor Control:

   1. Choose a stepper motor controller type (unipolar or bipolar), though a growing number are able to control both types. The number of leads is usually a dead give-away of the motor type: if the motor has 4 leads, then it is bipolar; should it have 6 or more leads, then it is unipolar.

    2. Choose the motor controller voltage range to match your motor’s  nominal voltage .

    3. Find out how much current per coilyour motor requires, and find out how much current (per coil) the stepper motor controller can provide.If you cannot find the current per coil, most manufacturers list the coil impedance. 

    4. As with DC motor controllers, the control method is an important consideration.

* **Related to our lab**

  In this lab, we will use the microcontroller on Boe-Bot to control the continuous servo motor so that we can make the car move around in other labs or final project.

* **Question for the topics or our lab**

 No question about this topic now!

### Compass sensors

* **introduction**

  A compass is a navigational instrument which is sensitive to the magnetic field of the earth. A typical compass has a magnetic strip which aligns itself with magnetic north, and from this, orientation can be determined. Thus, because a compass is used to determine just the direction of a magnetic field, they are considered scalar magnetometers.

  A digital compass sensor is not free to move the same way that an analogue compass is, as it is typically fixed to a circuit board. Consequently, an output corresponds to the orientation of a specific reference point of the compass.
  
  The Honeywell HMC5883L is a surface-mount, multi-chip module designed for
low-field magnetic sensing with a digital interface for applications such as lowcost
compassing and magnetometry. 

  The I2C serial bus allows for easy interface. The HMC5883L is a 3.0x3.0x0.9mm surface
mount 16-pin leadless chip carrier (LCC). Applications for the HMC5883L
include Mobile Phones, Netbooks, Consumer Electronics, Auto Navigation
Systems, and Personal Navigation Devices.

* **Related to our lab**

  In this lab, we will use HMC5883L as our digital compass.

* **Question for the topics or our lab**

 No question about this topic now!

