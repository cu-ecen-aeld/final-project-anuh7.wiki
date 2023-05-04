
# Overview
This project aims to create an Automotive Monitoring System utilizing pressure sensors. The application of this project would be to obtain pressure levels of the tires of the vehicle which can be used for safety. One of the primary applications is to improve vehicle safety. Low tire pressure can cause a tire blowout, which can be dangerous and can result in an accident. So this safety feature alerts the driver when the tire pressure is low or when there is a significant difference in the tire pressures between the tires. We shall employ server-client communication as fundamental means of data transfer. To display pressure levels, a 16x2 LCD shall be utilized on the client side. On the other hand, the sensors shall be interfaced on the server side. Both server and client shall run on Raspberry Pi hardware.

![Block diagram](https://user-images.githubusercontent.com/112423192/230817299-e31c07ac-1fed-47a9-9635-be3d8a8d3a09.jpeg)

## Project Goals
* Build a custom Embedded Linux Image using Buildroot for server
* Build a custom Linux image using Buildroot for client
* Interface BME280 sensor with Raspberry Pi using I2C for pressure data
* Implement client-server communication to transfer sensor data using socket programming
* Configuring the Buildroot build for I2C driver and Buildroot build for GPIO driver
* Interface 16x2 LCD to display sensor value

## Project Motivation
The main motivation for this project is to learn the Buildroot build environment and implement this on Raspberry Pi. Further, learn the I2C and GPIO driver configuration in the respective build environment

# Target Build System
We will be using Buildroot as the target build system for both the client Raspberry Pi board and for the server Raspberry Pi board.

# Hardware Platform
1. Raspberry PI 3 (1 each for Server and Client). One that is acquired from the department and the other one is of our own.
2. BME280 Pressure Sensor
3. 16*2 LCD Display

# Open Source Projects Used
The following open source projects will be used to build the final project:
* [Buildroot](https://buildroot.org/) on Raspberry pi.
* [I2C driver](https://www.kernel.org/doc/Documentation/i2c/dev-interface)


# Previously Discussed Content
* Socket communication done completed in Assignment 5
* Buildroot build

# New Content
* Interfacing pressure sensor using I2C driver
* GPIO configuration in buildroot
* Socket communication between 2 Raspberry Pi boards


# Shared Material
Raspberry Pi Hardware Support: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints

# Source Code Organization
* client Buildroot will be posted [here](https://github.com/cu-ecen-aeld/final-project-malolasimman)
* Server Buildroot will be posted [here](https://github.com/cu-ecen-aeld/final-project-anuh7)

Application code will be hosted in in a repository at [here](https://github.com/anuh7/final-project-assignment-anuh)


# Group Overview
Anuhya Kuraparthy - ([anku3943@colorado.edu](mailto:anku3943@colorado.edu))
* Buildroot environment bringup
* Developing I2C driver for pressure sensor
* Server socket communication

Malola Simman Srinivasan Kannan - ([masr4788@colorado.edu](mailto:masr4788@colorado.edu))
* Buildroot environment bring-up
* GPIO bring-up for LCD interface
* Client side Socket Communication

# Schedule Page
Project Schedule is found here : [Click Here](https://github.com/users/anuh7/projects/1/views/1?groupedBy%5BcolumnId%5D=39074036)

## Student Outline and Demo video:
Anuhya: [Project Outline](https://github.com/anuh7/final-project-assignment-anuh/wiki/Anuhya-Kuraparthy-Final-Project-Video) <br>
Malola Simman Srinivasan Kannan: [Project Outline](https://github.com/anuh7/final-project-assignment-anuh/wiki/Malola-Simman-Srinivasan-Kannan-Final-Project-Video)