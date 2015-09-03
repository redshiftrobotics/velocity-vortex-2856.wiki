#Introduction
Throughout the past week we have been working with the new software used by First Robotics for this season (and presumably future seasons) of the First Tech Challenge. Although there is not outstanding documentation, it is relatively easy to figure out basic functionality of the libraries written by Qualcomm simply by reading through the example code. This wiki will provide as a brain-dump for the members of SAAS Robotics as we experiment with the new development platform.

#Development Environment
Android Studio is a relatively heavy program, and as such their are some general guidelines to be followed when installing and working with it [this section should be expanded upon]:
* If WiFi speeds are less than 20mbps down, installers should be stored on-site so as to reduce install times
* On slower computers, multitasking while using Android Studio is generally a bad idea and can result in crashes.

As Java is developed to be compatible platform wide, it works nicely on Windows and Unix based systems. We have run it on OSX, Windows, and Linux (Arch and Debian in this case) with minimal problems. The only issue we have come across is the OSX and Windows both use a Media Transfer Protocol (MTP) to communicate with the Android devices where as Linux systems use Picture Transfer Protocol (PTP). For our purposes they work the same, however each mode must be set on the phone itself. This can be a little bit of a hassle and it is easier to just install packages on Linux which add support for MTP.

_tl;dr: If a device is displaying as null or offline in Android Studio check that it is in MTP mode or PTP mode depending on what OS you are running._