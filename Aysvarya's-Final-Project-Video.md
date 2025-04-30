##  Overview
This page overviews my contribution to the AESD Final Project, the Remote Server Monitoring Dashboard. Setup of the TCP server(Raspberry Pi 4b) and the TCP client (Laptop).Connecting Raspberry Pi and Laptop via Ethernet/Wifi, such that the server and client are on the same network and transmit system metrics.

##  Video Outline
The video demonstrates:
* Code Review
* Push button trigger to analyze system metrics and start the server that transmits data to the client
* Wifi verification
* Extra credit
* [Link to Video](https://drive.google.com/file/d/1-H2MLYdD89j2dF7pFJLehNskQ4mEee9P/view?usp=drive_link)

##  Challenges
My most difficult challenge when implementing this project were:
* Initially, I started development on a Raspberry Pi 3B, so I made the necessary modifications in the scripts accordingly. However, I later discovered that my RPi 3B was not functional. When I ported the code to an RPi 4, I overlooked updating the shared.sh script for the RPi 4, which caused the build process to fail. It took a significant amount of time to identify the root cause of this failure.

* Another challenge was establishing a Wi-Fi connection between the server and client. I was using vSphere as the client platform, which complicated the connection setup. Due to network restrictions or limitations in vSphere, I was unable to connect to the server over Wi-Fi, which hindered testing and communication between the two ends.

##  Lessons Learned
The most important topics I learned from this project were:
* To create a custom lightweight Linux image for the target hardware
* To enable GPIO, Wifi, and Ethernet support for my RPi 4b
* Complete understanding of adding custom packages and tools in the image


