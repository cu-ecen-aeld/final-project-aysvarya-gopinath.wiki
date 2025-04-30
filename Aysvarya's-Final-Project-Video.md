##  Overview
This page overviews my contribution to the AESD Final Project, the Remote Server Monitoring Dashboard.

##  Video Outline
See <TODO: insert link to video>

The video demonstrates:
* Setup of the TCP server(Raspberry Pi 4b) and the TCP client (Laptop)
* Connecting Raspberry Pi and Laptop via Ethernet/Wifi, such that the server and client are on the same network
* Push the button to trigger analysis and start the server that transmits data to the client
* Code Review
* [Link to Video](https://drive.google.com/file/d/1-H2MLYdD89j2dF7pFJLehNskQ4mEee9P/view?usp=drive_link)

##  Challenges
My most difficult challenge when implementing this project were:
* Initially, I started with Rpi 3b, so I made the required modifications in the scripts. After figuring out that my RPi 3 is not functional, while porting the code, I missed modifying the shared.sh, and my build was failing. 
*Using wifi to connect the server and client was not established because I was using vSphere as the client and not able to connect to server via wifi.

##  Lessons Learned
The most important topics I learned from this project were:
* To create a custom lightweight Linux image for the target hardware
* To enable GPIO, Wifi, and Ethernet support for my RPi 4b
* Complete understanding of adding custom packages and tools in the image


