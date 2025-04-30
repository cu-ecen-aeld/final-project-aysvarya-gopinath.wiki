## OVERVIEW
### Remote System Monitoring Dashboard
The project aims to provide system analysis of the Raspberry Pi 3b. It captures various system metrics, including CPU usage, Disk IO, network activity, CPU/GPU temperature, memory usage, running processes, system uptime, and system events/logs. A GPIO push button press on the Raspberry Pi 3b triggers the system analysis, and the metrics are collected. The Raspberry Pi acts as a TCP server transmitting the collected metrics over Wifi using sockets to a remote client(e.g, a mobile app).

## BLOCK DIAGRAM

![image](https://github.com/user-attachments/assets/3cfe958b-3cd9-4439-9e21-09fe2036a600)

## UPDATED BLOCK DIAGRAM
![aesd_final1 drawio](https://github.com/user-attachments/assets/7365bcf3-6c61-42d6-9945-820e1382ef4a)
![aesd_final1 drawio](https://github.com/user-attachments/assets/80f7cb35-f89b-47f9-8250-e5be7016c173)

## GOALS
* Building a lightweight custom image for target hardware using  buildroot
* Exploring Wifi/Ethernet setup on Raspberry Pi
* Configuring the GPIO push button
* Achieving TCP server-client model

## HARDWARE PLATFORM
* [Raspberry Pi 3B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/)

## BUILD SYSTEM
 * Buildroot is the target build system

## OPEN SOURCE PROJECTS
* [Buildroot](https://buildroot.org/)
* [Busybox](https://git.busybox.net/buildroot)
* [wpa_supplicant](https://w1.fi/wpa_supplicant/)

## PREVIOUSLY DISCUSSED CONTENT 
* Socket server application - TCP socket server-client code from the assignments will be used.
* Buildroot implementation -Buildroot implementation code from the assignments will be used.

## NEW CONTENT 
* Wifi implementation
* GPIO Push button interface

## SHARED MATERIAL
N/A

## SOURCE CODE ORGANIZATION
* [Build system](https://github.com/cu-ecen-aeld/final-project-aysvarya-gopinath)
* [Application code](https://github.com/aysvarya-gopinath/aesd_final_project)

## TEAM MEMBERS
Aysvarya Gopinath

## BLOCKERS IDENTIFIED
* A compatible client to receive TCP socket data is required. App choice not finalized/tested yet.
* Display of system metrics on the client needs proper data parsing and UI logic

## SCHEDULE PAGE
[Project schedule](https://github.com/users/aysvarya-gopinath/projects/3/views/1)

## DEMO VIDEO
[Final Project Demo](https://github.com/cu-ecen-aeld/final-project-aysvarya-gopinath/wiki/Aysvarya's-Final-Project-Video)





