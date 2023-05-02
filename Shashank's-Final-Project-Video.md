# Overview
This page provides an overview of Shashank Chandrasekaran's contribution to the AESD Final Project: **PiSecure - A smart Home Security System**

# Video Outline
The demo video can be found [here](https://drive.google.com/file/d/1J6DyzAD-wd0W3bV1mNTm8N9f04m3J15t/view?usp=share_link)

The video covers the following:
* Project Overview
* Buildroot setup on Raspberry Pi
* Wifi setup
* Userspace socket server and client 
* IR sensor and camera integration in server
* Functional Demo

# Challenges
My most difficult challenges when implementing this project were:
* Enabling the Wifi in the Raspberry Pi. The Pi was not assigned IP address on startup. After going through the kernel messages on startup, the root cause was found and the issue was resolved by manually loading the Wifi module on bootup using modprobe in the init script.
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
* One important lesson learned was adding and testing packages incrementally in buildroot instead of adding all packages at once

