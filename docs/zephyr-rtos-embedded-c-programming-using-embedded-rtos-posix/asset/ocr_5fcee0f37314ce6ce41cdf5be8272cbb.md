# CHAPTER 7 DEVELOPING ZEPHYR BLE APPLICATIONS

Starting with ATT, the file zephyr\include\zephyr\bluetooth\att.h defines the various error codes for Error response PDUs and for the Common Profile error codes. It also provides an enum for enhanced and unenhanced channels.

```
enum bt_att_chan_opt {
/** Both Enhanced and Unenhanced channels can be used */
BT_ATT_CHAN_OPT_NONE = 0xo,
/** Only Unenhanced channels will be used */
BT_ATT_CHAN_OPT_UNENHANCED_ONLY = BIT(0),
/** Only Enhanced channels will be used */
BT_ATT_CHAN_OPT_ENHANCED_ONLY = BIT(1),
};
```

A good way to learn how to develop Bluetooth Low Energy (BLE) applications with Zephyr RTOS, and the way to follow to go beyond the introductory coverage in this chapter, is to study the basic and the more advanced BLE samples by building them, running them, and then going through the code carefully and looking at the various data structures, macros, and function prototypes in the corresponding header files.

In this section, some basic BLE examples will be explored to serve as a starting point for developing more complex applications and the study of some of the more complex samples given in the nRF Connect SDK and Zephyr sources. Study of these examples will also help in becoming familiar with the way the Zephyr source code tree is structured and becoming proficient in reading and studying the source code.

A key file is zephyr/subsys/bluetooth/host/att_internal.h, which is the header file concerned with attribute protocol handling. It defines all the relevant data structures, function pointer types, and the ATT API-associated function prototypes such as those for bt_att_init, bt_att_create_pdu, bt_att_send, and bt_att_req_send.