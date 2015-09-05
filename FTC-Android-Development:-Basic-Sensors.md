# Core Module Sensors

Most sensors can be connected through the 'Core Interface Module', which can be declared with the class DeviceInterfaceModule:

    DeviceInterfaceModule interfacemodule;

This works the same as the motor and servo hubs where you declare the motor or servo hub and then bind it to a hardware device:

    interfacemodule = hardwareMap.deviceInterfaceModule.get("interface_module");

'interface_module' is of course the name of the Core Interface Module in the RC configuration file. You will then bind to the physical sensors as well again similar to how you would a servo or motor:

    button = hardwareMap.touchSensor.get("button_sensor");

Declaring variables such as:
    
    DeviceInterfaceModule interfacemodule;
    TouchSensor button;

should all be done in init() and the assigning them to physical devices should be done in loop().

# Onboard Phone Sensors

See [this FTC forum post][1] for some details.

# Image Processing

_Coming Soon_

 [1]: http://ftcforum.usfirst.org/showthread.php?4473-Access-to-phone-sensors&highlight=phone+sensors