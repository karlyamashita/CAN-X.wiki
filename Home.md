Welcome to the CAN-X wiki!

> Note: Now that CAN-X has been updated to work in CDC mode, some information here maybe outdated. I have not gone through this whole section to make adjustments.

### About Me
This CAN-X is a hobby of mine that i decided to start. Why? Because I've been using IntrepidCS Neo-VI Fire/Fire2 for many years, 15 years to be exact but recently due to job changes, I have not been in possession of a CAN bus analyzer. So I've decided to use hardware that I have lying around and wrote some firmware to turn a development kit into a CAN bus analyzer. I'm still in the process of finishing the software for Windows.

For those who don't know me, i used to work for PAC in Santa Ana, CA. The TR-7 was my very first product I designed for them. I was the one who designed the SWI-X, SWI-RC, OnStar interfaces, etc. I started reverse engineering the CAN bus starting maybe back in 2005. I worked on the Chrysler LSFTCAN and MS CAN bus before going on to GM's SWCAN. 

My tool of choice, which was expensive but cheaper than Vector Tools, is the Intrepidcs Neo-VI Red/Fire/Fire2 with Vehicle Spy 3 software. How does spending ~$5500 sound for a hobbyist? 

Vehicle Spy 3 software is great software. One  of the things I like about it was that it would briefly highlight the data byte that changes. This makes it easier to spot what CAN ID that maybe some modul. Like for instance a DoorLock module, you want to see the open/close bit highlight. That's what I've have working in this CAN-X software. But also there are many features that was not needed, at least for me. If Intrepidcs was affordable, then I would be using their tools as a hobbyist for sure and this project would not have come about, lol.   

### Description
CAN-X is a USB to CAN bus analyzer software that works using several hardware devices from different companies.
* ~~ST [STM32F4-Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html) kit with Mikro Elektronika [STM32F4-Discovery Shield](https://www.mikroe.com/stm32f4-discovery-click-shield). The firmware can be found here https://github.com/karlyamashita/USB_to_CAN~~
* ~~*** NEW *** I've just added the source code for the [CANable](https://canable.io/) interface from protofusion.org. https://github.com/karlyamashita/CANable_USB_CAN~~
* ~~Here is hardware that has two CAN controllers https://github.com/karlyamashita/CAN_USB_Dual_CAN~~
* ~~Next hardware I'll be working on is https://github.com/karlyamashita/STM32F407VET6_Learning~~

CAN-X was meant to be a simple program without all the bells and whistles. It's main purpose was to view data, add description names to the ArbId's. And to transmit a list of messages. I've seen layouts of other programs and i just don't see them being intuitive. This prompted me to design one to be better. Well at least for me. We all have our own preferences, lol.    

CAN-X is still in the development stage. It is written in WPF in VS ~~2017~~ 2019. If there are bugs, please let me know. This version will be basic one. 


### What is working
* Receiving CAN bus messages seems to be working. You can Right Click on a specific message to bring up a menu to save to Transmit or Receive Messages in Message Editor.
* You can add to the Transmit Messages under Message Editor. Then in the Message Monitor you can click the send button. A green round icon will display to indicate where in the messages it was sent. 
* You can save a Project files of the Transmit and Receive messages that you've added in the Message Editor tab.
* In the Edit Messages for Receive, you can add a description of an ID. When viewing messages the description will show on screen so you can identify that ID was sent on the CAN bus. You can also add notes as well.
* You can change the baud rate by selecting the drop down menu. The BTR box will be filled with the appropriate CAN_BTR value. This will be eventually removed and was just merely for me to glance at what value was going to be sent to the CANable V3 device.
* You can Save the received messages as a CSV file which you can open in Excel for viewing. 
* I finally got the cells that have data changing, highlight in green for a brief second. That makes it easier to spot what data is changing as shown below.
 * When connecting to device, queries for version, hardware and apb1 frequency. When device replies, info is shown in status bar.

<img width="1259" height="*" alt="Image" src="https://github.com/user-attachments/assets/afd29cf9-de79-42e6-9967-d92ae0aef776" />

### What is being worked on next
* ~~Filter and masks~~ This will be done in a Pro version of CAN-X
* Issues with `Line` count, Rx and Tx count when switching between `Scroll` and Non-Scroll mode.
* ~~It seems that the CANable device sends back the wrong baud rate value. But sending the baud rate when selecting the dropdown seems to work.~~ 
* `AutoTx` transmit timing is not accurate. Depending on the rate the messages are being sent, they lag about 40ms ~ 100ms or more. 
* ~~During debugging in Visual Studio the Received messages screen is ok, but when running stand alone the data flashes when lot of data is being received.~~
<br><br>Added 8/11/2025<br>
- ~~When you `Scroll` it receives ok, But when you uncheck the `Scroll`, new received message are not shown on the GUI.~~
- ~~When you `Clear` the received message, received messages are no longer being printed on the GUI.~~
- ~~Saving received messages seems to be out of order in Excel sheet.~~ 
- ~~Context Menu selection to save Rx/Tx data~~
- ~~`AutoTx` is not showing sent messages~~
- ~~CAN Mode. Listen only mode doesn't seem to be working.~~
- ~~Auto get APB1 clock rate so that I can choose the correct BTR rate to send.~~

~~### USB driver~~
~~This project uses this USB driver https://github.com/karlyamashita/HidUsb
It's a separate project but CAN-X needs to reference this USB project. Or once your compile it, you can copy the UsbHid.dll to the CAN-X project and reference it instead.~~
CAN-X is now using COM Port to connect to the CANable V3 devices.

### Firmware for STM32F072C8
updated 8/18/2025<br>
The firmware for the hardware can be found here https://github.com/karlyamashita/CANable_STM32F072C8

### Testing
I originally was using a original CANable with Cangaroo sending receiving to CAN-X. Now I can use two CANable hardware with CANable V3 firmware to send/receive CAN messages. 






