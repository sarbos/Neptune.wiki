### Protocol

The protocol will have the following requirements:
* motor commands
* configuration commands for peripherals
* raw sensor data
* computed sensor data
* Peripheral control commands (Lights, claws, etc)
* semi-autonomous commands
* emergency alerts (leak in hull, pressure to high, overheating, etc.)


### Emulator

The device emulator will essentially be a c++ program that connects to the host application and sends and receives data via tcp over the device protocol. It will most likely not include camera functionality, but should be able to emulate all of the other functions. It could also potentially be used as a unit testing platform.

