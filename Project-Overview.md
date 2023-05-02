# Overview
The proposed project involves the use of two Raspberry Pi devices to create a home security system. One Raspberry Pi is configured as a socket server and is equipped with a Logitech Camera and a IR sensor. It captures images whenever motion is detected and sends them over TCP to the other Raspberry Pi device, which is set up as a client.

The client Raspberry Pi processes the received image stream using openCV, which involves segmentation and comparison with known faces to determine if the person on the camera is an intruder or not. In case the face is recognized, the system unlocks the door using a relay, whereas if the face is not recognized, an LED is turned on to indicate a possible break-in attempt.

Overall, this project aims to improve home security by using advanced image processing techniques to accurately identify potential intruders.

## Goals
* Build custom Linux distribution images for the target Raspberry Pi devices using Buildroot.
* Integrate the IR sensor with the system to enable successful image capture with a USB camera. 
* Implement image streaming between the client and server using socket programming to ensure reliable data transfer.
* Develop image processing and segmentation algorithms using OpenCV to facilitate accurate face recognition.
* Integrate the relay for automatic door lock/unlock and LED for indicating possible break-in attempts.

## Motivation
The home security system project using Raspberry Pi devices is an excellent opportunity to learn essential concepts in Embedded Linux projects while also building upon the concepts learned during class.
This project involves building custom Linux distributions using Buildroot, integrating sensors and peripherals with Raspberry Pi devices, implementing socket programming for inter-device communication, and developing computer vision algorithms using OpenCV.

## Block Diagram

![image](https://user-images.githubusercontent.com/111919475/235593186-7e0b5479-008d-4f63-b5b7-93422c4e26d3.png)


# Target Build System
The target build system would be Buildroot.

# Hardware Platform
Two Raspberry Pi 3 boards would be utilized. We will procure these boards from the department.
Following additional hardware we would be used:
1) IR sensor
2) Logitech Camera
3) Relay
4) LED

# Open Source Projects Used
* [OpenCV](https://opencv.org/)
* [Node-RED](https://nodered.org/)
* https://www.stefanocottafavi.com/raspberry_buildroot_xcompile/
* https://core-electronics.com.au/guides/face-identify-raspberry-pi/ 

# Previously Discussed Content
* Socket Programming from assignment 6
* Custom Linux Image build using Buildroot 

# New Content
* Deploying actual Linux image into Raspberry Pi
* Interfacing Camera through USB
* Integrating IR sensor, relay and LED through GPIO pins
* Implementing face recognition algorithm using OpenCV

# Shared Material
* https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot
* https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Facial-Recognition-Application-using-OpenCV-3-on-Buildroot

# Source Code Organization
Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-shashankchandrasekaran.git

Application code will be hosted in in a repository at https://github.com/cu-ecen-aeld/final-project-harshberiwal.git

# Group Overview

## Team project members:
* Shashank Chandrasekaran (shch3704@colorado.edu)
  * Buildroot Setup on Raspberry Pi
  * Socket Server and client implementation
  * Interfacing IR sensor

* Harsh Arun Beriwal (habe1910@colorado.edu)
  * Camera Interfacing
  * Facial Recognition using OpenCV at client
  * Relay and LED integration with Pi

# Schedule Page
The project schedule can be found [here](https://github.com/users/shashankchandrasekaran/projects/2)

# Student Video Demos
* [Shashank Chandrasekaran](https://drive.google.com/file/d/1J6DyzAD-wd0W3bV1mNTm8N9f04m3J15t/view?usp=share_link)
* [Harsh Beriwal](https://drive.google.com/file/d/1Df_73t03bs5l9HlkmCe_-n1CWjwNvkNl/view)