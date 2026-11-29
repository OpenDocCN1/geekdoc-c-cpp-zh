# # CHAPTER 7 DEVELOPING ZEPHYR BLE APPLICATIONS

device connects to it, it generates simulated heart rate values. The heart rate profile is documented on the BLE website at www.bluetooth.com/specifications/specs/heart-rate-profile-1-0/.

The command can be built using west; the command to build the application for the nRF52840 DK board is west build -b nrf52840dk_nrf52840 and then flashed to the target board using the command west flash.

Running the application and connecting and disconnecting should produce output something like the following in a terminal console such as PuTTY:

```
*** Booting Zephyr OS build v3.1.99-ncs1-1 ***
[00]Bluetooth initialized
Advertising successfully started
:00:00.004,455] <inf> sdc_hci_driver: SoftDevice Controller build revision:
29 5c 92 f1 36 81 92
d1 b7 a9 f0 f1 99 e9 4c 19 |)........L.
1f 23 83 4a
|.#J
[00:00:00.007,354] <inf> bt_hci_core: HW Platform: Nordic Semiconductor (0x0002)
[00:00:00.007,415] <inf> bt_hci_core: HW Variant: nRF52x (0x0002)
[00:00:00.007,415] <inf> bt_hci_core: Firmware: Standard Bluetooth controller (0x00) Version 41.37468 Build 2457941745
[00:00:00.008,575] <inf> bt_hci_core: Identity: E9:BF:4E:DE:93:87 (random)
[00:00:00.008,605] <inf> bt_hci_core: HCI: version 5.3 (0x0c) revision 0x11d8, manufacturer 0x0059
[00:00:00.008,636] <inf> bt_hci_core: LMP: version 5.3 (0x0c) subver 0x11d8
```