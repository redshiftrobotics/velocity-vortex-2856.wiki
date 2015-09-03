#Introduction
Throughout the past week we have been working with the new software used by First Robotics for this season (and presumably future seasons) of the First Tech Challenge. Although there is not outstanding documentation, it is relatively easy to figure out basic functionality of the libraries written by Qualcomm simply by reading through the example code. This wiki will provide as a brain-dump for the members of SAAS Robotics as we experiment with the new development platform. Also a side note, at the end of every section there will be a tl;dr (To Long; Didn't Read) which will summarize the section.

_tl;dr: We've been experimenting with the new development platform provided by First and will be dumping our findings here._

#Terminology [WIP]
**OpMode:** A program that is run on the robot.

**Robot Control App (RC):** The device that code is uploaded to in Android Studio.

**Driver Station App (DS):** The device that runs the OpModes and displays telemetry from the Robot Control App.


Some of the terminology is a little bit convoluted, for instance First calls the Robot Controller App an SDK. The Git repo is entitled ftc_sdk which is misleading because it is not actually an SDK, it is just an app that should be opened in Android Studio under which all the programs the robot will use are run. Which brings us to the next section.

_tl;dr: The FTC SDK is actually just an app under which programs (opmodes) run._

#Setup [WIP]
Android Studio is a relatively heavy program, and as such there are some general guidelines to be followed when installing and working with it [this section should be expanded upon]:
* If WiFi speeds are less than about 20mbps down, installers should be stored on-site so as to reduce install times (although this is a good idea regardless of internet speeds).
* On slower computers, multitasking while using Android Studio is generally a bad idea and can result in crashes.

As Java is developed to be compatible platform wide, it works nicely on Windows and Unix based systems. We have run it on OSX, Windows, and Linux (Arch and Debian in this case) with minimal problems. The only issue we have come across is the OSX and Windows both use a Media Transfer Protocol (MTP) to communicate with the Android devices where as Linux systems use Picture Transfer Protocol (PTP). For our purposes they work the same, however each mode must be set on the phone itself. This can be a little bit of a hassle and it is easier to just install packages on Linux which add support for MTP.

USB debugging is also an important factor in connecting to the RC to upload code from Android Studio. This needs to be enabled on the phone side and can be accessed in the developer options of the device. If it is note enabled the device will not appear in the IDE.

Also a fair amount of configuration needs to be done on the RC side. This will be discussed further in a later post.

_tl;dr: If a device is displaying as null or offline in Android Studio check that it is in MTP mode, that USB Debugging is enabled and that the computer has the correct drivers installed._

#Developing
This section will be broken up into smaller categories each relating to something interesting we discovered while setting up and using the development environment.

###Importing
The first thing to do to begin development is **IMPORT**, the ftc_sdk into Android Studio... It is very important to import instead of open, we are still investigating why although we think it has to do with dependencies not being correctly registered when simply opening the project. After importing the project it should automatically import every time Android Studio is started.

###Applications and Sub-applications
The basic premise of Android Development is that you develop an app and then build and upload it to a device. Normally you would then run the application (which Android Studio does automatically after upload) and then your application would do its thing. 

###Object Oriented Programming
There are many different ways in which First (or Qualcomm who is developing the libraries for First) could have gone about making their libraries/sdk/app (whatever you want to call it, this was discussed in the last section). Some would have been more practical than others but they chose to go with a heavily object-oriented approach. Anyone interested in programming be familiar or familiarize themselves with at least the basics of object-oriented programming.

###Inheritance
Another important principle is inheritance in the context of one class inheriting or extending another. In Java this would look something like this:

    public class YourOpMode extends OpMode
    {
        
    }

This allows for use of the methods contained within OpMode, but also extend their functionality.

    public class YourOpMode extends OpMode
    {
        @Override
        public void loop(){
            //robot does things in here
        }
    }

In the above example the YourOpMode class overrides the method named 'loop()'. In OpMode 'loop()' contains nothing and is simply a method that is designed to be overridden with whatever code you want to run when your OpMode begins. This is the most basic level of inheritance and it is an important concept for developers using the First infrastructure (or doing any other programming) to understand it.

###Event Loop
The event loop implemented by the OpMode class is very similar to the event loop used by the Arduino programming language. There are two main methods, 'init()' and 'loop()'. init() is executed at the beginning of the application and basically sets everything up. This only needs to be executed once as it is just for initializing things. When init() has finished loop() runs and continues running until the program is terminated. If an OpMode extends the 'OpMode' class the loop() runs asynchronously while if an OpMode extends 'LinearOpMode' it will run synchronously. A basic idea of the difference between async and synchronous programming is a good idea here but not necessary.

###Telemetry
One of many major improvements with the switch to Qualcomm's libraries from RobotC is the ability to quickly and easily send relevant data (telemetry) between the Robot Controller and the Drive Station. This makes it extremely easy to get simple readouts like joystick position or motor encoder values, something that was tedious at best in RobotC. Below is the single line of code necessary to send telemetry from the RC to the DS.
    
    telemetry.addData ("1", "Displayed Name" + variableToRead);


_tl;dr: Import the ftc_sdk app instead of opening it, all the programs the robot runs are actually contained with in another Android app and are referred to as OpModes, Object Oriented Programming and Inheritance are two important programming principles to know, the OpMode event loop is similar to the one used by Arduino, and there is now the ability to relay important information between the RC and DS quickly and easily. Run on sentence? Whats that?_

#Conclusion
So far this seems way better than the development environment used in previous years.