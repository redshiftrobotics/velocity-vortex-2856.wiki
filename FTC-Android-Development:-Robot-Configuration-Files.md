Most of the time, configuration will work properly from the phone. However, this is not always the case. Bugs in the FTC software sometimes make this impossible. For these cases, you have to manually edit the robots configuration files with adb.

Upload any .xml file to the ZTE, just run:

    adb push YourProgram.xml /storage/emulated/legacy/FIRST/YourProgram.xml

This file will appear as in the settings menu where you can choose a configuration! 

To create the actual xml file, just use the following format:

    <?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
    <Robot>
        <MotorController name="drive_controller" >
            <Motor name="right_drive" port="1" />
            <Motor name="left_drive" port="2" />
        </MotorController>
    </Robot>

If you want to use a motor controller with two motors, use the following syntax:

    <MotorController name="drive_controller" >
        <Motor name="right_drive" port="1" />
        <Motor name="left_drive" port="2" />
    </MotorController>

TO use an I2C device with the Core Device Interface Module, use this configuration. 

    <DeviceInterfaceModule name="Device Interface Module 1" serialNumber="AL00VEZD">
        <I2cDevice name="imu" port="0" />
    </DeviceInterfaceModule>
