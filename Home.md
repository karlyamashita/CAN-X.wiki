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

<img width="1259" height="*" alt="Image" src="https://github.com/user-attachments/assets/afd29cf9-de79-42e6-9967-d92ae0aef776" />

### What is being worked on next
* `AutoTx` transmit timing is not accurate. Depending on the rate the messages are being sent, they lag about 40ms ~ 100ms or more. 
* When buffer runs out, it is supposed to delete the 1st row (bump it out). However it seems to delete all messages.

### Firmware for STM32F072C8
updated 8/18/2025<br>
The firmware for the hardware can be found here https://github.com/karlyamashita/CANable_STM32F072C8

### Testing
I originally was using a original CANable with Cangaroo sending receiving to CAN-X. Now I can use two CANable hardware with CANable V3 firmware to send/receive CAN messages. 

### `CAN-X_Setup` project
This project, which is part of the Visual Studio solution, was for the earlier version of CAN-X where a USB driver library needed to be included. So the setup would install CAN-X with the driver. Since CAN-X has been changed to using CDC, this driver is no longer needed so this project is not needed, for now. I'm just leaving it just in case I need it later. You can just place the CAN-X.exe file anywhere on your computer and run it.

## CAN Jammer
I have a new project in mind called the CAN Jammer. It will help develop a gateway type of interfaces.

* I've made interfaces to work with the factory radio. I have to fake the radio into thinking it's in reverse in order to turn on the backup camera input even though the vehicle is driving forward. Video in motion as they would call it.
* I've had to fake the factory radio into Satellite radio mode in order to get BT audio to play through the radio. (This was before BT was available in factory radios)
* Adding aftermarket amplifiers to the factory audio system. The audio output from the radio was a fixed level but CAN messages controlled the volume/fading at the factory amplifier. I'd just use the same CAN messages to control an audio controller in the aftermarket interface that sent audio signals to the aftermarket amplifier.

Though using a single CAN bus analyzer with was doable to design these types of interfaces, it took time to figure out which side, Node or vehicle, was sending the CAN messages. 

In some scenarios, I did have a custom gateway device that only passed CAN messages back and forth. I use Vehicle Spy3 to capture both sides of the CAN messages and with the timestamp, would know which side was sending the actual CAN message first. It helped a lot. 

So the CAN Jammer was in the back of my mind for many years. So now that there are dual CAN bus devices out there, I'm looking to create the CAN Jammer. The FW and Software will be designed to allow the device to go in between a CAN node of interest and the rest of the other Nodes, which will act as a gateway. It will still pass messages through as though it wasn't in the picture. However,
* You can block certain CAN ID's from passing through on either side.
   * This will make it even faster in knowing which side is sending the CAN message without seeing the timestamp.
   * You can block a VIN number, or replace the VIN number. Some 3rd party devices are locked to a VIN number. Now you can connect the 3rd party device to any car.
* You can modify bits/bytes of certain CAN ID's as they are passing through the CAN Jammer.
  * Maybe you want to simulate the car is in reverse while driving to open the reverse camera port to test your video interface.
  * Maybe the factory radio needs to see the vehicle in park in order for it to allow you to enter navigation destination. Now you can override the CAN message and send a park message while still driving.


Right now I'm trying to work with a few companies to get my hands on a dual CAN bus device to test with. I've contact some, but they use NXP, GD105RB or some other kind of microcontroller. One company has a STM32G474xx and I'm trying to get around the export/tariffs issue which doesn't allow them to ship to USA.   


