#Introduction

There are many different elements that come together to physically move a robot. Here is our findings on controlling motors and servos using the First Libraries.

#Overview

The main communication is between the RC and DS (obviously). The RC then interprets the information coming from the DS and uses it in whatever way is specified in the currently running OpMode, dishing out and receiving values from the other controllers (motor, servo, I2C, etc).

#Configuration

Basically on the Robot Controller navigating into 'Settings' and the 'Configure' will allow you to tell the RC how to address (what the names are) of the various motors, servos and their controllers. In an OpMode motors are registered like this:
    
    drive_motor_controller = hardwareMap.dcMotorController.get("drive_controller");

    left_motor = hardwareMap.dcMotor.get ("left_drive");
    right_motor = hardwareMap.dcMotor.get ("right_drive");

The first line assigns the DcMotorController named driver_motor_controller to the Drive Controller that is interfacing 