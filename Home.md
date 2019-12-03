Welcome to the CAN-X wiki!

### About Me
This CAN-X is a hobby of mine that i decided to start. Why? Because I've been using IntrepidCS Neo-VI Fire/Fire2 for many years, 15 years to be exact but recently due to job changes, I have not been in possession of a CAN bus analyzer. So i decided to use hardware that i have lying around and wrote some firmware to turn a development kit into a CAN bus analyzer. I'm still in the process of finishing the software for Windows. Maybe more tweaks to the firmware for added features?


### Description
CAN-X is a USB to CAN bus analyzer software that works using a couple hardware devices.
* ST [STM32F4-Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html) kit
* Mikro Electronica's [STM32F4-Discovery Shield](https://www.mikroe.com/stm32f4-discovery-click-shield).
* The firmware can be found here https://github.com/karlyamashita/USB_to_CAN


### Software
CAN-X is still in the development stage. There is more work needed on the software side. 

* Currently you can receive CAN bus messages.
* You can change the baud rate by selecting the drop down menu. The BTR box will be filled with the appropriate CAN_BTR value.
* You can Save the received messages as a CSV file which you can open in Excel for viewing. 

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
The firmware for the hardware can be found here https://github.com/karlyamashita/USB_to_CAN

### Testing
I currently don't have access to the Fire2/VSPY3 so I have been using SocketCAN on my Linux Laptop using a CAN interface that uses the native can0 network.
I'm currently using a Python script to send and receive messages at different baud rates. Damn this SocketCAN chokes when i try to send messages fast. I need the Fire2!!!! 






