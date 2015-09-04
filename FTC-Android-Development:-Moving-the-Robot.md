#Introduction

There are many different elements that come together to physically move a robot. Here is our findings on controlling motors and servos using the First Libraries.

#Overview

The main communication is between the RC and DS (obviously). The RC then interprets the information coming from the DS and uses it in whatever way is specified in the currently running OpMode, dishing out and receiving values from the other controllers (motor, servo, I2C, etc).

#Configuration

Basically on the Robot Controller navigating into 'Settings' and the 'Configure' will allow you to tell the RC how to address (what the names are) of the various motors, servos and their controllers. In an OpMode motors are registered like this:
    
    drive_motor_controller = hardwareMap.dcMotorController.get("drive_controller");

    left_motor = hardwareMap.dcMotor.get ("left_motor");
    right_motor = hardwareMap.dcMotor.get ("right_motor");

The first line assigns the DcMotorController named driver_motor_controller to the Drive Controller that has been named 'drive_controller' in the active configuration file on the RC. Then it assigns the DcMotors (DcMotor is a class just like DcMotorController of which instances are created) to their respective motors specified in the config. You can then set the motor speed with some code like this:

    left_motor.setPower(lpower);
    right_motor.setPower(rpower);

lpower and rpower are typically (for Teliop at least) set to a scaled value of the joystick inputs... Also on the topic of gamepads, the buttons are now booleans! Cleaner if statements!