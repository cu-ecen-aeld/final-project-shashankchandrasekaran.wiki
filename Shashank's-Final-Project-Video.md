# Overview
This page provides an overview of Shashank Chandrasekaran's contribution to the AESD Final Project: **PiSecure - A smart Home Security System**

# Video Outline
<TODO: insert link to video>

The video covers the following:
* Project Overview
* Buildroot setup on Raspberry Pi
* Wifi setup
* Userspace socket server and client 
* IR sensor and camera integration in server
* Functional Demo

# Challenges
My most difficult challenge when implementing this project were:
* Enabling the Wifi in the Raspberry Pi. The Pi was not assigned IP address on bootup. On debugging, it was found few settings in buildroot had to be 
enabled like auto scan, dhcp. Even after this, the wifi module was not loaded at startup which was strange as devtmfps + mdev was enabled in system configuration which should have automatically the brmfmac wifi module at startup. To resolve this, the module was modprobe in the init script to manually load the module on boot.
