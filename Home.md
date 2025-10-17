Welcome to the CAN-X wiki!

CAN-X is for use with the CANable_STM32F072C8 bus adapters. In the future there will be a CAN-X Pro version to support CANable_STM32G431C8 that uses FDCAN. 

>Note: CAN-X is updated to use USB in CDC (COM Port) mode. Custom HID is not used anymore as the USBHID driver was very limiting and would cause some errors during connection of the CANable to the PC.

> Be sure you clone the `CAN-X_CDC` branch and not the master branch.

### Release
The first pre release executable can be downloaded from here [pre release](https://github.com/karlyamashita/CAN-X/releases)

### About Me
Hello, I'm Karl from SoCal. This CAN-X is a hobby of mine that i decided to start. Why? Because I've been using IntrepidCS Neo-VI Fire/Fire2 for many years, 15 years to be exact but recently due to job changes, I have not been in possession of a CAN bus analyzer. So I've decided to use hardware that I have lying around and wrote some firmware to turn a development kit into a CAN bus analyzer. I'm still in the process of finishing the software for Windows.

For those who don't know me, i used to work for PAC in Santa Ana, CA. The TR-7 was my very first product I designed for them. I was the one who designed the SWI-X, SWI-RC, OnStar interfaces, etc. I started reverse engineering the CAN bus starting maybe back in 2005. I worked on the Chrysler LSFTCAN and MS CAN bus before going on to GM's SWCAN. 

My tool of choice, which was expensive but cheaper than Vector Tools, is the Intrepidcs Neo-VI Red/Fire/Fire2 with Vehicle Spy 3 software. How does spending ~$5500 sound for a hobbyist? 

Vehicle Spy 3 software is great software. One  of the things I like about it was that it would briefly highlight the data byte that changes. This makes it easier to spot what CAN ID that maybe some CAN module you're looking for. Like for instance a DoorLock module, you want to see the open/close bit/byte highlight briefly. That's what I've have working in this CAN-X software. But also there are many features that was not needed, at least for me. If Intrepidcs was affordable, then I would be using their tools as a hobbyist for sure and this project would not have come about, lol.   

### Description
CAN-X is a USB to CAN bus analyzer software that works using several hardware devices from different companies.
[Supported CAN devices](https://github.com/karlyamashita/CANable_STM32F072C8)

CAN-X was meant to be a simple and minimal program without all the bells and whistles. It's main purpose was to view data, add description names to the ArbId's and view ASCII data.

I needed something better and intuitive when transmitting a list of CAN messages. I've used Cangaroo and other CAN analyzer software and I just don't see them being intuitive for transmit CAN messages. This prompted me to design a software to be better. Well at least for me. We all have our own preferences, lol.    

CAN-X is still in the development stage. It is written in WPF in VS ~~2017~~ 2019. If there are bugs, please let me know. This version will be basic one. 

In the future I will be working on a `CAN-X Pro` version of software with the bells and whistles. But no where near what Vehicle Spy 3 can do.

>Note: I'm not a software Engineer. My main profession is writing firmware for Microcontrollers like Microchip/Atmel, TI, ST, etc. So yes, CAN-X could be written better, but I don't have the skills in this area. 

### What is working
* Receiving CAN bus messages seems to be working. You can Right Click on a specific message to bring up a menu to save to Transmit or Receive Messages in Message Editor.
* You can add to the Transmit Messages under Message Editor. Then in the Message Monitor you can click the send button. A green round icon will display to indicate where in the messages it was sent. 
* You can save a Project files of the Transmit and Receive messages that you've added in the Message Editor tab.
* In the Edit Messages for Receive, you can add a description of an ID. When viewing messages, the description will show on screen so you can identify that ID was sent on the CAN bus. You can also add notes as well.
* You can change the baud rate by selecting the drop down menu. The BTR box will be filled with the appropriate CAN_BTR value. This will be eventually removed and was just merely for me to glance at what value was going to be sent to the CANable V3 FW device.
* You can Save the received messages as a CSV file which you can open in Excel for viewing. 
* I finally got the cells that have data changing, highlight in green for a brief second. That makes it easier to spot what data is changing as shown below.
 * When connecting to device, queries for version, hardware and apb1 frequency. When device replies, info is shown in status bar.
 * Support CAN devices that have dual CAN bus support. These devices have one STM32 that uses 2 CAN controllers. See [CAN Jammer project](https://github.com/karlyamashita/CAN_Jammer_STM32F405RG).

<img width="1259" height="*" alt="Image" src="https://github.com/user-attachments/assets/afd29cf9-de79-42e6-9967-d92ae0aef776" />

### What is being worked on next
* `AutoTx` transmit timing is not accurate. Depending on the rate the messages are being sent, they lag about 40ms ~ 100ms or more. 
* When buffer runs out, it is supposed to delete the 1st row (bump it out). However it seems to delete all messages.
* Add the ability to filter on certain CAN ID's
* Support multiple CANable devices at once like the Innomaker USB2CAN-X2.  
* Support CANable V2.0 with FDCAN. STM32G431 variant. 
* Work on range of bits for signal names. 
  * An example would be for `System Power Mode` where cars have 4 key positions, 0:Off, 1:Accessory, 2: Ignition, 3:Crank. 
  * This usually uses 2 bits in the CAN data. The Message Monitor in CAN-X will show the name (user creates string name) of the key position it is in.
* Import DBC files.

### Firmware for STM32F072C8
updated 8/18/2025<br>
The firmware for the hardware can be found here https://github.com/karlyamashita/CANable_STM32F072C8

### Testing
I originally was using a original CANable with Cangaroo sending receiving to CAN-X. Now I can use two CANable hardware with CANable V3 firmware to send/receive CAN messages. 

### `CAN-X_Setup` project
This project, which is part of the Visual Studio solution, was for the earlier version of CAN-X where a USB driver library needed to be included. So the setup would install CAN-X with the driver. Since CAN-X has been changed to using CDC, this driver is no longer needed so this project is not needed, for now. I'm just leaving it just in case I need it later. You can just place the CAN-X.exe file anywhere on your computer and run it.



