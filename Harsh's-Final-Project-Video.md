# Overview
This page provides an overview of Harsh Beriwal's contribution to the AESD Final Project: **PiSecure - A smart Home Security System**

# Video Outline

The Video can be found [here](https://drive.google.com/file/d/1Df_73t03bs5l9HlkmCe_-n1CWjwNvkNl/view?usp=share_link)

The video covers the following:
* Project Overview
* OpenCV setup on Buildroot for Raspberry Pi
* Camera Interfacing - Clicking and Storing Images
* Socket Client Integration with Face Recognition using OpenCV and Numpy 
* GPIO Interfacing for Relay and LED
* Functional Testing and Demo

# Challenges

Setup and Installing the packages for certain part of the project were the major issues with the project. I also faced issues with the face Recognition code but were fixed using Trail and Error. Below are the major challenges that were overcome in the project. 

* OpenCV Setup - OpenCV setup was causing a problem with this [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot) from previous student. The OpenCV setup on Raspberry Pi 4B was causing an issue with the image so we settled on Raspberry Pi 3B. Even, for the Raspberry pi 3B, I got a Makefile Error (suffix of object files were mismatching because of the discrepancy in the setup steps) and which were fixed by doing a clean and changing the shared.sh before the build. 

* Installing all packages for Face Recognition - I was able to get the Face Recognition working on Raspbian OS. But, for getting it to work on Buildroot, I needed a lot of packages like Python-OpenCV, Pyexpat for Xml parsing and support for CMake and Dlib. The issue started with the xml packages not building into the target package. That was fixed by doing a Python Reconfigure, which deletes all the stamp files related to the python package and reinstalls it. The immediate next issue was with cv2. After checking the Buildroot GitHub, it was clear that OpenCV needs a Python sub-package to be installed. Although I added it, I was getting a Cmake error. Apparently, it was looking for the CMake in a temporary folder on my system where it didn't exist. This was fixed by uninstalling the Cmake and doing a fresh rebuild. 

* Modifying the Face Recognition Module to be fast and reliable - Understanding the Face Recognition model and optimizing it for fast and stringent face comparison was a challenge. Initially, the model was saying Match even for unknown faces. This was fixed by changing the tolerance in the model to 0.5 from 0.7. This makes the model to be re-trained and only say it's a match when the distance between the known and unknown object is less than or equal to 0.5. This made the check more stringent and gave better face recognition results. Another issue was with the time, it used to take almost 3 minutes to give a result of face comparison. This was fixed by reducing the image resolution of both known and unknown images. 

# Lessons Learned

I gained significant knowledge and experience through this project, particularly in the following areas:

* Setting up buildroot on real hardware 
* Configuring Wifi module on Buildroot and establishing SSH link between two embedded systems. 
* OpenCV setup on Raspberry Pi.
* Connecting and interfacing with the camera and sensor
* Implementing socket server and client programming
* Developing Python programs for face recognition using OpenCV

Additionally, an essential lesson that I learned was the importance of gradually adding and testing packages in buildroot, instead of adding them all at once.
