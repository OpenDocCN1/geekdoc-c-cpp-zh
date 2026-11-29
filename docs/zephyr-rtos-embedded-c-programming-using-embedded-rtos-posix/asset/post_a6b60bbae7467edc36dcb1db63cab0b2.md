
```c
// Client socket creation
tcpClientSocket = socket( serverAddress.sin_family,
SOCK_STREAM, IPPROTO_TCP );
if ( tcpClientSocket < 0 ) {
    LOG_ERR( "TCP Client error: socket: %d\n", errno );
    k_sleep( K_FOREVER );
}
```

```c
// Connect to TCP echo server
k_msleep( TCP_CLIENT_WAIT_TO_SEND_MS );
connectionResult = connect( tcpClientSocket,
    ( struct sockaddr * )&serverAddress,
    sizeof( serverAddress ) );
if ( connectionResult < 0 ) {
    LOG_ERR( "TCP Client error: connect: %d\n",
        errno );
    k_sleep( K_FOREVER );
}
```

```c
LOG_INF( "TCP Client connected correctly" );
pTransmitterBuffer = TCPClientMessage;
do {
```

```c
    sentBytes = send( tcpClientSocket,
        TCPClientMessage,
        sizeof( TCPClientMessage ), 0 );
    if ( sentBytes < 0 ) {
        LOG_ERR( "TCP Client error: send: %d\n",
            errno );
        close( tcpClientSocket );
        LOG_ERR( "TCP Client error Connection
        closed\n" );
    }
```

```c
LOG_INF( "TCP Client mode. Sent: %d", sentBytes );
pTransmitterBuffer += sentBytes;
```

```c
missingBytesToSend -= sentBytes;
} while ( missingBytesToSend );
}
```

An example of a PC side TCP echo server written in Python is given in this, next, code snippet:

```python
import socket
import sys
import string
import random
server_ip_address = '192.168.1.86'
size = 1024
server_port = 31337
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = (server_ip_address, server_port)
sock.bind(server_address)
# Listen for incoming connections
sock.listen(1)
while True:
    print('waiting for a connection')
    connection, client_address = sock.accept()
    try:
        print('connection from', client_address)
        # Receive the data pieces and retransmit them as
        # they arrive
        while True:
            data = connection.recv(size)
            if data:
                print("data received: ", data)
                connection.send(data)
    finally:
        connection.close()
```

## Testing Out the BSD Sockets Example

The “big bang” approach is to start the PC side UDP and TCP servers running, flash the application to the target board, and then run the PC side UDP and TCP clients and collect the log messages sent from the target board to the PC terminal emulator and to note the output messages from the PC side Python servers and clients.

Alternatively by only starting up some of the threads in the target board application (by modifying the main() function), the individual components can be tested one at a time.

## References

- 1. https://www3.nd.edu/~mhaenggi/NET/wireless/802.11b/Data%20Link%20Layer.htm
- 2. www.makeuseof.com/tag/wep-wpa-wpa2-wpa3-explained/
- 3. https://standards.ieee.org/beyond-standards/the-evolution-of-wi-fi-technology-and-standards/
- 4. https://documentation.meraki.com/General_Administration/Tools_and_Troubleshooting/Analyzing_Wireless_Packet_Captures
- 5. https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/zephyr/connectivity/networking/api/net_mgmt.html
- 6. https://documentation.meraki.com/MR/Wi-Fi_Basics_and_Best_Practices/Extending_the_LAN_with_a_Wireless_Mesh_Link
- 7. https://documentation.meraki.com/MR/Wi-Fi_Basics_and_Best_Practices/802.11w_Management_Frame_Protection_MFP
- 8. www.nordicsemi.com/-/media/Software-and-other-downloads/Product-Briefs/nRF7002-DK_Product-Brief-v1.0.pdf
- 9. https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/gsg_guides/nrf7002_gs.html

## Index

### A

- Access point, 580
- mobile station, 580
- Acknowledgment (ACK) scheme, 575
- Actions View, 95, 97
- Active scanning, 358
- Activity synchronization, 56, 59, 60
- Actual driver functions, 105, 441
- ADC (Analog to Digital) conversion, 3, 20, 445
- Advertising Data (AD), 359, 362
- An entry, 56, 128, 471
- APP_BMEM and APP_DMEM, 413
- APP_DMEM, 412
- Application Programming Interfaces (APIs), 217, 439, 441
- Applications View, 91
- app_memory subsystem, 205
- _arch_syscall_invoke0(), 177
- _arch_syscall_invoke6(), 177
- Architecture-specific subdirectories (dts</ARCH>), 459
- Arduino connectors, 507
- ARG_UNUSED, 156, 560

- ARM Cortex M7 processor, 381, 382
- ARM Cortex M devices, 26
- ARM Cortex M microcontroller, 51
- ARM processor-based boards, 126
- ARM TrustZone security, 587
- __ASSERT() macro, 146
- Asynchronous exceptions, 50
- Asynchronous protocol, 443
- Attribute protocol (ATT), 308, 314, 317, 318, 343, 344, 347, 372
- Automatic memory partitions, 202, 413
- AVR, 19
- AWS FreeRTOS, 25, 26
- Azure RTOS ThreadX, 25, 26

### B

- Bar-device, 461
- Barrier synchronization, 56, 57
- Battery service (BAS) characteristics, 339, 340
- Client Characteristic Configuration Descriptor, 341
- configuring dongle to emulate, 339
- Battery service (BAS) (cont.) in Connection Map, 342
- Battery service (BAS) (cont.) and HRS, 354
- LightBlue app, 342
- properties, 340
- BBC Microbit v2, 75
- Big bang approach, 651
- Binary semaphore, 34, 35, 38, 40, 41, 43
- Binding and bus controller nodes, 469-470
- BLE actors central, 315, 316
- peripheral, 315
- BLE APIs nRF Connect SDK, 343-346
- Zephyr, 343-346
- BLE peripheral application, 327, 333
- array of services, 353
- Battery Service, 342
- BLE broadcaster, 315
- BLE central, 315
- bt_ready() function, 354
- and central, 316, 325
- and central running, 371
- connection callback functions, 353
- dongle, 336-338
- GAP roles, 347
- GATT server, 331
- heart rate service (HRS), 349-351
- HR (Heart Rate) GATT Service, 347
- I/O, 327
- LightBlue app, 342
- nRF5u, 342
- nRF52840 DK, 356
- nRF53840 DK, 348
- nRF Toolbox app, 349
- prj.conf file, 352
- PuTTY, 348
- Zephyr source code tree, 347
- BLE security, 325-326
- BLE thermometer, 317
- blink() helper function, 149
- Blinky application, 105
- Bluetooth, 356-365
- Bluetooth 5, 324
- Bluetooth Low Energy (BLE), 26, 74, 535
- actors, 315, 316
- APIs, 343-346
- architecture, 307, 308
- ATT, 317, 318, 343, 344, 347, 372
- attribute operations, 322
- Bluetooth 5, 324
- broadcast connections, 311
- building and testing applications, 327
- building, programming, and configuring host roles, 347
- callback function, 358
- characteristics, 319, 320
- client emulator app, 338
- connected function, 365–371
- connection map, 333–335
- connections and connection events, 313, 314
- controller gateway connectivity, 307
- data attributes, 317, 318
- data hierarchy, 319
- dongle in central mode, 331, 332
- dongle in peripheral mode, 336–338
- GATT attribute, 319
- HCI, 314, 316
- keyboards, 305
- link layer, 309, 310
- link layer addressing, 312
- logical link control and adaptation protocol (L2CAP) layer, 314
- mice, 305
- nRF52840 dongle, 327, 329–331
- nRF Connect, 328, 329
- packet types, 312, 313
- peripheral (see BLE peripheral)
- physical layer (PHY), 308, 309
- power mode emulation, 339–342
- profiles, 320
- requests, 323, 324
- sensor, 307
- standards, 306
- structure in Zephyr source code, 347
- transfer data, 306
- transmission range, 306
- unicast connections, 310, 311, 314
- uses, 307
- version, 306
- Bluetooth SIG, 306
- Bluetooth Smart, 306
- BME280_DEFINE macro, 493
- BME280 sensor, 481, 491
- BOARD.dts file, 458, 459
- Bosch BME280 environmental sensor, 481
- BSD functions, 386
- BSD Sockets API, 377, 386, 387
- Build-specific actions, 92
- bytes_from_str(), 627

### C

- Callback handler function, 398
- Callbacks, 533
- callback structure, 594
- Central/heart rate monitor, 356–365
- Cheshire Cat model, 475
- Child-binding, 467, 468, 474
- Chip flash memory, 20
- CivetWeb embedded HTTP server, 386
- CivetWeb module, 386
- Client Characteristic Configuration Descriptor (CCCD), 322
- CMake, 28
- CMakeLists.txt file, 146, 606
- CMSIS v2 APIs, 28
- Code reusability, 24
- Command Creation Macros, 405
- Command-line interface (CLI), 28, 517
- Common embedded system application scenario, 217, 218
- Communication patterns, 58, 59
- Communications serial link, 19
- Compatible property, 454, 461
- Complex application development, 508
- ## concatenation operator, 494
- Concurrency, 29
- Condition variables, 48
- CONFIG_DISK_ACCESS, 278
- CONFIG_NET_PROMISCUOUS_MODE, 379
- CONFIG_NET_TC_RX_COUNT, 378
- CONFIG_NET_TC_TX_COUNT, 378
- CONFIG_NET_VLAN, 378
- CONFIG_THREAD_CUSTOM_DATA, 141
- CONFIG_USERSPACE, 133, 141, 142, 413, 426
- connected function, 365-371
- CONTAINER_OF macro, 263, 264
- Continuous integration and continuous development (CI/CD), 508, 511
- Cooperative threads, 139
- Copy Build Command, 93
- Cortex-M23 and Cortex-M33, 135
- Counter watching function, 158
- Counting semaphore, 35, 36, 38
- COUNT_LIMIT, 157
- C preprocessor, 459
- Credit tracking synchronization, 39
- Critical section, 59
- Custom linker snippets, 547
- Cypher text (CT) thread, 207

### D

- Data attributes, 317, 318
- Data-centric communication, 58
- Data transfer, 62
- Data transmission, 445
- DBus, 531
- #define, 146, 295, 619
- Delayable work, 258-259
- Details View, 93
- Development kits, 507
- Device driver model, 97, 98, 103, 455
- Device drivers, 66, 67
- Device driver types, 103
- DEVICE_DT_GET macro, 492-496
- device_get_binding(), 455
- Device-related configuration, 633
- Devicetree binding and bus controller nodes, 469-470
- binding files syntax, 462-468
- bindings, 459-462
