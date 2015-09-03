#Introduction
Throughout the past week we have been working with the new software used by First Robotics for this season (and presumably future seasons) of the First Tech Challenge. Although there is not outstanding documentation, it is relatively easy to figure out basic functionality of the libraries written by Qualcomm simply by reading through the example code. This wiki will provide as a brain-dump for the members of SAAS Robotics as we experiment with the new development platform. Also a side note, at the end of every section there will be a tl;dr (To Long; Didn't Read) which will summarize the section.

_tl;dr: We've been experimenting with the new development platform provided by First and will be dumping our findings here._

#Setup
Android Studio is a relatively heavy program, and as such there are some general guidelines to be followed when installing and working with it [this section should be expanded upon]:
* If WiFi speeds are less than about 20mbps down, installers should be stored on-site so as to reduce install times (although this is a good idea regardless of internet speeds).
* On slower computers, multitasking while using Android Studio is generally a bad idea and can result in crashes.

As Java is developed to be compatible platform wide, it works nicely on Windows and Unix based systems. We have run it on OSX, Windows, and Linux (Arch and Debian in this case) with minimal problems. The only issue we have come across is the OSX and Windows both use a Media Transfer Protocol (MTP) to communicate with the Android devices where as Linux systems use Picture Transfer Protocol (PTP). For our purposes they work the same, however each mode must be set on the phone itself. This can be a little bit of a hassle and it is easier to just install packages on Linux which add support for MTP. [Add information about USB debugging]

_tl;dr: If a device is displaying as null or offline in Android Studio check that it is in MTP mode, that USB Debugging is enabled and that the computer has the correct drivers installed._

#Terminology [WIP]
**OpMode:** A program that is run on the robot.

**Robot Control App:** The device that code is uploaded to in Android Studio.

**Driver Station App:** The device that runs the OpModes and displays telemetry from the Robot Control App.


Some of the terminology is a little bit convoluted, for instance First calls the Robot Controller App an SDK. The Git repo is entitled ftc_sdk which is misleading because it is not actually an SDK, it is just an app that should be opened in Android Studio. Which brings us to the next section.

_tl;dr: The FTC SDK is actually just an app._

#Developing
The first thing to do to begin development is **IMPORT**, the ftc_sdk into Android Studio... It is very important to import instead of open, we are still investigating why although we think it has to do with dependencies not being correctly registered when simply opening the project. After importing the project it should automatically import every time Android Studio is started.