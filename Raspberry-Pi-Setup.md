# OS and Drivers

**Before installing the necessary drivers onto the Raspberry Pi, Raspbian or another Debian-based OS must be installed onto the Pi's micro SD card**

* Boot up the Raspberry Pi, connected to a computer running Ubuntu or other Linux distribution via a Cat5 cable, and set network settings for the computer to IPV4. Input "ping -b 'eth0 broadcast address'" where "eth0 broadcast address" is from ifconfig on the host computer.

* Using the arp command, find the IP address of the Pi and input "ssh@address" to interface into the Pi from the computer, where "address" is the IP address of the Raspberry Pi.

* Install and update the necessary software for the Pi
      * sudo apt-get update
      * sudo apt-get install build-essential git vim oracle-java8-jdk

# Sensor/Actuator Devices

* Throughout our development process, we have been adding functionality for Phidget devices.   
* Thus far, PhysiCloud acknowledges the Spatial Phidget, Phidget GPS, Phidget RFID, and the Phidget Interface Kit device.  

* PhysiCloud does not yet support actuators. 