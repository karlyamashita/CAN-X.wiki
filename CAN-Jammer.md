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


<img width="1400" alt="Image" src="https://github.com/user-attachments/assets/773870bf-7f0d-4879-8636-c9fcb9a15790" />

#### Update
9-8-2025 - I have working FW on a USBCAN-2A dual CAN device. Once a majority of CAN-X is working for this CAN Jammer, then I can release the FW.


