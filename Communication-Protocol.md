# Protocol

The protocol has the following requirements:
* motor commands
* configuration commands for peripherals
* raw sensor data
* computed sensor data
* Peripheral control commands (Lights, claws, etc)
* semi-autonomous commands
* emergency alerts (leak in hull, pressure to high, overheating, etc.)

## Format
Each packet will have a packet header, and data field.

#### Header

|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Packet Type |unsigned byte | Essentially an enumeration for the types described above     |
|Priority    |unsigned byte | How quickly should the receiver be handling this             |
|Sequence    |unsigned byte | potentially necessary for order is we use udp instead of tcp |

#### Control Packets

##### Speed Motor 
|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Motor ID    |unsigned byte |
|Direction   |bool          |
|Speed       |float         |
|Duration    |int           |

##### Position Motor 
|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Motor ID    |unsigned byte |
|Degree      |float         |
|Speed       |float         |

##### Relay control
|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Relay ID    |unsigned byte |
|Enable      |bool          |

#### Data Packets

##### Sensor data
|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Sensor Type | int          |
|Sensor ID   | int          |
|Data        | char*        | 

##### Computed Data
|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Data Type   | int          |
|Data        | char*        |

##### Alerts
|Field       | Type         | Purpose
|------------|--------------|--------------------------------------------------------------|
|Alert Type  | int          | Error, interrupt, hardware malfunction?
|Threat Level| int          | how serious is it?
|Subsystem   | int          | Is it software, motors, main board, power?
|ID          | int          | Specific part of the subsystem (motor ID, sensor ID, IC, etc)




## Emulator

The device emulator will essentially be a c++ program that connects to the host application and sends and receives data via tcp over the device protocol. It will most likely not include camera functionality, but should be able to emulate all of the other functions. It could also potentially be used as a unit testing platform.
