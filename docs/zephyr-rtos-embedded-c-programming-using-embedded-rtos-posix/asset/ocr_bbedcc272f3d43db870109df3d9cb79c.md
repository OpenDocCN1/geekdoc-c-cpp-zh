| Broadcaster | Peripheral | Observer | Central |
| :--- | :--- | :--- | :--- |
| Does not need to have a radio receiver | Must have both a transmitter and a receiver | Does not need to have a radio receiver | Must have both a transmitter and a receiver |
| There is no bidirectional data transfer | Capable of bidirectional data transfer | There is no bidirectional data transfer | Capable of bidirectional data transfer |
| Can function with reduced hardware and a reduced BLE software stack | Requires a full BLE software stack | Can function with reduced hardware and a reduced BLE software stack | Requires a full BLE software stack |

It is possible to implement a BLE device that can act as both a central and a peripheral.

An example of such a multi-role BLE device is a device that can monitor multiple sensors (peripheral devices) and, concurrently, advertise its presence to a smartphone so as to allow access to sensor data via a mobile app interface.

Important HCI (Host Controller Interface) elements include GAP (Generic Access Profile), GATT (Generic Attribute Profile), and ATT (Attribute Protocol) and are overviewed in the following sections.

# HCI – Generic Access Profile (GAP)

The Generic Access Profile (GAP) is mandatory as it defines how BLE devices interact with each other and is what makes it possible for BLE devices to interoperate, communicate, and exchange data with each other. It is concerned with the various modes and roles of BLE devices and includes things such as advertisements (advertising, scanning, advertising parameters, advertising data, scanning parameters), connection establishment (initiating, accepting, connection parameters), and security.