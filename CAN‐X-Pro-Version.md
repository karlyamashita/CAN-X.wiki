I plan on making a pro version of CAN-X in the future.

* Add the ability to filter on certain CAN ID's
* Support multiple CANable devices at once. 
* Support CAN devices that have dual CAN bus support.
  * These devices will need custom firmware to work with CAN-X Pro
* Support CANable V2.0 with FDCAN. STM32G431 variant. 
* Work on range of bits for signal names. 
  * An example would be for `System Power Mode` where cars have 4 key positions, 0:Off, 1:Accessory, 2: Ignition, 3:Crank. 
  * This usually uses 2 bits in the CAN data. CAN-X Pro will show the name (user creates string name) of the key position it is in.