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

If you want to have a specific configuration, here is the syntax for these:

Motor Controller

    <MotorController name="drive_controller" >
        <Motor name="right_drive" port="1" />
        <Motor name="left_drive" port="2" />
    </MotorController>

Core Device Interface

    <?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
    <Robot>
        <DeviceInterfaceModule name="Device Interface Module 1" serialNumber="AL00VEZD">
        </DeviceInterfaceModule>
    </Robot>