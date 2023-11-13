# Overview

The "Wireless Image Transfer System" project involves the utilization of two Raspberry Pi devices, one acting as a server connected to a camera and the other as a client. The server captures RGB frames using device drivers implemented for the camera, following Video for Linux 2 (V4L2) standards. After capturing and converting the frames to RGB format, they are transmitted to the client through TCP/IP communication using socket programming.

The client, equipped with an SD card, receives and stores the transmitted frames. It has the capability to send commands to the server, allowing for control over the frame transfer process. For instance, the client can initiate or halt the image transfer based on specific requirements. This system is particularly valuable for scenarios such as underwater image capture, where the server captures images beneath the water surface and wirelessly transmits them to the shore. Applications include underwater research, environmental monitoring, or any situation where remote image transfer and analysis are essential.

## Goals

1. Custom Raspberry Pi Linux Images: Build customized Linux images tailored for optimal performance on Raspberry Pi hardware, ensuring compatibility with the wireless image transfer system.

2. Socket Programming for Image Transfer: Develop socket programming applications for both server and client Raspberry Pi devices to establish a reliable TCP/IP communication channel for image transfer.

3. Device Driver Development: Implement device drivers for the camera, following Video for Linux 2 (V4L2) standards, to enable the server Raspberry Pi to capture RGB frames efficiently.

4. Integration of Wireless Communication: Integrate wireless communication protocols into the Linux build, facilitating seamless and secure data transfer between the server and client devices.

5. SD Card Image Storage: Enable the client Raspberry Pi to efficiently store received RGB frames onto an SD card, ensuring proper organization and retrieval of transferred images.

6. Command-Control Functionality: Implement command-control functionality, allowing the client to send specific commands to the server, such as starting or stopping the image transfer process.

7. Documentation and User Guide: Create comprehensive documentation and a user guide for the wireless image transfer system, providing clear instructions for setup, configuration, and troubleshooting.

## Block Diagram

![Wireless image transfer (1)](https://github.com/Rishikesh38/Aesd_Final_Project/assets/86314597/0157d964-3a13-4a8b-b2e9-fe723a2e613c)



# Target Build System
The project will leverage the Buildroot build system for its development.

# Hardware Platform
The project employs two Raspberry Pi 4 boards, both of which have been procured from the department. Additionally, the camera utilized in this project has also been acquired through the department's resources.

# Open Source Projects Used

# Previously Discussed Content

# Buildroot-base

# New Content

# Shared Material


# Source Code Organization


# project member

# Schedule Page

