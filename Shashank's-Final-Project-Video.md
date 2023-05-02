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
My most difficult challenges when implementing this project were:
* Enabling the Wifi in the Raspberry Pi. The Pi was not assigned IP address on bootup. On debugging, it was found few settings in buildroot had to be 
enabled like auto scan, dhcp. Even after this, the Wifi module was not loaded at startup which was strange as devtmfps + mdev was enabled in system configuration which should have automatically loaded the brmfmac WiFi module at startup. To resolve this, the module was modprobe in the init script to manually load the module on boot which fixed the error.
* The socket client was continuing to read from socket even after server had transferred a complete image. Due to this, the program was not proceeding. This was rectified by first sending image size from server and at the client side, stop receiving from socket once the bytes received matches the image size. 
* Debugging the reason of face recognition python code not running even when all the packages were installed in buildroot. Somehow, the cv2 (open cv) package was not recognized by the python code. The issue was resolved by creating the repo from scratch and first ensuring cv2 in python was imported successfully and then install the other packages incrementally.

# Lessons Learned
The most important topics I learned from this project were:
* Setting up buildroot on actual hardware
* Debugging Wifi module setup on Buildroot using kernel logs
* OpenCv setup on Raspberry Pi
* Interfacing camera and sensor
* Socket server and client programming
* Face recognition Python programming using OpenCv
* One important lesson learned was adding and testing packages incrementally in buildroot instead of adding all packages at once.

