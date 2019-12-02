Welcome to the CAN-X wiki!

### About Me
I'm not a professional Windows programmer but can figure things out. I can design basic testing software to interface products under test, or test jigs. So if you're asking yourself why am i doing it this certain way, well i don't have tons of experience and haven't been around C# programmers to learn the trick of the trades.

I am actually a bare metal Firmware programmer. I've coded on Microchip PIC 12/16/18,24 and dsPIC33 for 13 years. Then for the last several years I have been programming on ST Arm Cortex-M3/M4 and a little bit on the Freescale Arm Cortex-M?. I'm the guy who has made On-Star interfaces, Steering Wheel Control interfaces, amplifier replacement interfaces or anything to do with CAN bus. I love reverse engineering CAN bus data. I've been using IntrepidCS Neo-VI Fire/Fire2 with Vehicle Spy3 for many years. I've actually started off with the Neo-VI Blue with VSPY2 back around in 2005-2006, lol. 

And I'm also and Electrical Engineer that designs hardware using Altium Designer to layout schematics and laying out PCB. So even though my job titles show Electrical Engineer, I do spend just as much time writing firmware as i do making hardware. I have to reverse engineer CAN bus data, write code, debug, write more code... 

I'm starting to learn robotics and computer vision. I'm a jack of all trades :) 


### Description
CAN-X is CAN bus analyzer software that works with ST's [STM32F4-Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html) kit and Mikro Electronica's [STM32F4-Discovery Shield](https://www.mikroe.com/stm32f4-discovery-click-shield). Click on Images in the Pages on the right side of this website.

### Software
CAN-X is still in the development stage. There is more work needed on the software side. 

* Currently you can receive CAN bus messages.
* You can change the baud rate by selecting the drop down menu. The BTR box will be filled with the appropriate CAN_BTR value.
* You can Save the received messages as a CSV file which you can open in Excel. You can clear the received messages window.

### What is being worked on next
* Message Editor for Received messages. You'll be able to right click on a message in the Received window and save to the Received messages. Then you'll be able to assign a name to the CAN ID.
* Message Editor for the Transmit messages. You'll be able to add Tx messages and then from the transmit window you can click a button to transmit messages.  

### What is pending
* Filter and masks
* You cannot transmit messages from the Transmit window below the Receive window. Those are just some dummy values for testing.
* The Message Editor is obviously not even started
* Listen only and Time Stamp is not done
* Save/Open the project
* Menu items are not done
* Buttons 1,3,4 do send messages from the Transmit list but for testing purposes. They will be removed later. 
* Transmit messages at a periodic rate.
* Load saved messages to transmit.
* Enable/Disable scrolling of messages. If not scrolling then show count and highlight data that is changing.



### Firmware
The Firmware for the STM32F407 is mostly done. I'm still working on the uart interface for debugging purposes. It'll show CAN messages received as well. The STM32F407 uses Custom HID for the USB which runs at Full Speed. There is no need to install drivers. The STM is running at 42 mHz for ABP1 peripheral. I used a CAN bus baud rate calculator from http://www.bittiming.can-wiki.info/
I used Seg1=11 and Seg2=2 throughout all the baud rates. I only change the prescaler for the different baud rates.  
I will upload the source code soon after i get the uart debugging finished.

### Testing
I currently don't have access to the Fire2/VSPY3 so I have been using SocketCAN on my Linux Laptop using a CAN interface that uses the native can0 network.
I'm currently using a Python script to send and receive messages at different baud rates. Damn this SocketCAN chokes when i try to send messages fast. I need the Fire2!!!! 






