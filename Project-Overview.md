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

## Motivation 

The inspiration behind the "Wireless Image Transfer System" project is to delve into the realm of embedded systems, networking, and image processing using Raspberry Pi devices. The project aims to facilitate hands-on learning and skill development by implementing custom device drivers for camera interfacing, socket programming for TCP/IP communication, and the integration of SD card storage.

By working on this project, I will gain practical insights into the intricacies of Linux-based systems, understanding how to create a tailored environment to support image processing and wireless data transfer. This project seeks to harness the potential of Raspberry Pi devices for transferring image data seamlessly, opening avenues for applications such as underwater research, environmental monitoring, and remote image analysis. It serves as a practical learning experience, allowing me to deepen my knowledge in the domains of embedded linux and wireless communication.

## Block Diagram

![Wireless image transfer (1)](https://github.com/Rishikesh38/Aesd_Final_Project/assets/86314597/0157d964-3a13-4a8b-b2e9-fe723a2e613c)



# Target Build System

The project will leverage the Buildroot build system for its development.

# Hardware Platform

The project employs two Raspberry Pi 4 boards, both of which have been procured from the department. Additionally, the camera utilized in this project has also been acquired through the department's resources. The Raspberry Pi 4 supports buildroot and socket programming. It has slots to interface I/O like camera. 

Two [Raspberry pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) (Comes with SD card's)

[Camera](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html)

# Open Source Projects Used

[V4L2](https://www.kernel.org/doc/html/v4.9/media/kapi/v4l2-intro.html)

[Buildroot](https://buildroot.org/)

Will update as per usage. 

# Previously Discussed Content

1) Sockets : [HERE](https://github.com/cu-ecen-aeld/assignments-3-and-later-Rishikesh38/blob/main/server/aesdsocket.c)
2) Buildroot : [HERE](https://github.com/cu-ecen-aeld/buildroot-assignments-base)
3) Utilizing character driver concepts for device interaction, incorporating principles of timers and scripting for enhanced functionality and efficiency in system operations.

# New Content

1) Customizing Buildroot images for Raspberry Pi.
2) Camera drivers
3) Image processing
4) SD card writeback 

# Shared Material

Leveraging insights, materials and my own code base from the Real-Time Embedded Systems (RTES) course to enhance capabilities in image processing and camera interfacing : [REFERENCE/CREDITS](https://sites.google.com/colorado.edu/ecen5623-summer)

# Source Code Organization

Entire Code base will be available at [HERE](https://github.com/cu-ecen-aeld/final-project-Rishikesh38)

As of now I am planning to use the above repo only for both source and build system. But, I might switch the plan and use two separate repo's like below

Source : [HERE](https://github.com/cu-ecen-aeld/final-project-Rishikesh38)

Buildroot : [HERE](https://github.com/Rishikesh38/Aesd_Final_Project)

# Schedule Page
Project Schedule is [HERE](https://github.com/users/Rishikesh38/projects/2)
