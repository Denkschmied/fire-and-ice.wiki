# Configuration of your Raspberry Pi 
This section provides the instructions for preparing your Raspberry Pi to be connected with Matlab & Simulink. Follow the procedure and you will be able to successfully connect your Raspberry Pi with a PC via wlan. The setup routine has been tested with Matlab R2019a (9.6.0.1072779).

Connecting Raspberry with Matlab can be done as follows:
1. Install Raspian Stretch with desktop and recommended software from: [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)
2. Set password for user "pi" on Raspberry. System will ask during installation of Raspian Stretch for password setup.
3. Enable SSH on Raspberry Pi: [https://www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/)
4. Enable interfaces i.e. I2C, Serial etc. on Raspberry Pi: [https://www.raspberrypi.org/documentation/configuration/raspi-config.md](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
5. Connect Raspberry Pi to local wlan: [https://www.raspberrypi.org/documentation/configuration/wireless/desktop.md](https://www.raspberrypi.org/documentation/configuration/wireless/desktop.md)
6. Open console on Raspberry Pi and type in "ifconfig", you will see the IP adress of the wlan adapter under "wlan0 inet:" the IP adress looks like e.g. 192.168.0.100, write down the IP adress for later use!
7. Install matlab-rpi type in console "sudo apt-get install matlab-rpi".
8. Open Matlab on remote PC. Update to latest software version of Matlab (recommended).
9. Install "Simulink Support Package for Raspberry Pi Hardware" via Add-On Explorer: [https://de.mathworks.com/videos/add-on-explorer-106745.html](https://de.mathworks.com/videos/add-on-explorer-106745.html)
10. You will be asked to setup Raspberry Pi during installation of support package, to setup Raspberry Pi with Matlab & Simulink follow these steps:

Alternatively Raspberry Pi setup can be triggered by klicking the gear symbol of one of the Raspberry Pi support packages.

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Start_Setup.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Start_Setup.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Selection.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Selection.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Installtion_Selection.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Installtion_Selection.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Connect.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Connect.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Libraries_Selection.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Libraries_Selection.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Install.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Install.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Peripherals.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Peripherals.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Reboot.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Reboot.JPG)

![https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Examples.JPG](https://github.com/Denkschmied/fire-and-ice/blob/master/20190422_PI_Examples.JPG)

11. After setup has been successfully completed a Raspberry Pi object can be created in Matlab. To create this object type into Matlab "mypi=raspi('IP adress of Raspberry Pi','Username','Password')" and hit enter. An example is shown in the following picture:

![](https://github.com/Denkschmied/fire-and-ice/blob/master/20190418_Matlab_PI_Setup_Code.JPG)

