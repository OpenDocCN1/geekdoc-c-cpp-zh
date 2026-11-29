
## UART Communications Between a Target Board and a PC

A handler that toggles the state of an LED associated with the button being pressed could be implemented along the following lines:

```
void pin_isr(const struct device *dev, struct gpio_callback *cb, uint32_t pins) {
    gpio_pin_toggle_dt(&led);
}
```

The argument, cb, points to a static (global) variable of type struct gpio_callback, which stores the address of the callback function and the bitmask corresponding to the pin being used. Initialization involves the function gpio_init_callback(), which takes a pointer to the pin callback data structure, a function pointer to the isr callback function, and a bitmask associated with the target pin as follows:

```
gpio_add_callback(button.port, &pin_cb_data);
```

The macro BIT(n) produces an unsigned integer with bit position n set. Finally, the callback function is added by calling gpio_add_callback() as follows:

```
gpio_add_callback(button.port, &pin_cb_data);
```

Most modern PCs do not have DB9 connector RS232 ports. Typically a device wishing to communicate with a PC over RS232 does so over a virtual COM port realized by a chip/device that provides an RS232 to USB interface and exposes a virtual COM port on the PC.

Many embedded processor development boards contain some kind of interface MCU that is involved not only in assisting with serial communications between the target board MCU but also with programming, logging, and debugging. This MCU will have a USB interface for connecting to the PC workstation and a serial interface connecting it to the core processor itself. The UART connections on the nRF52840 System on Chip (SoC) that connect to the interface MCU are summarized in Table 3-2.

The block diagram shown in Figure 3-23 for the nRF52840 DK board shows just such an approach.

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_124_0.png)

### Figure 3-23. nRF52840 DK board schematic block diagram

Table 3-2 shows which processor GPIO pins correspond to which UART functionalities.

### Table 3-2. GPIO-UART pins

| GPIO nRF52840 | nRF52840 UART |
|---|---|
| P0.05 | RTS |
| P0.06 | TXD |
| P0.07 | CTS |
| P0.08 | RXD |

## CHAPTER 3 ZEPHYR RTOS APPLICATION DEVELOPMENT ENVIRONMENTS AND ZEPHYR APPLICATION BUILDING PRINCIPLES

In principle, a UART only requires two signal lines to successfully communicate: a TXD (transmit data) and RXD (receive data) line as well as a common ground line (used as a reference point). When communicating with another UART device, the TXD line will be attached to a corresponding RXD line, and vice versa. No clock line is used with the UART protocol. Rather, users instead specify a particular baud rate for the two devices to operate at. The UART standard specifies two extra lines, namely, RTS (ready to send) and CTS (clear to send). The RTS and CTS lines, if connected, are responsible for flow control. If flow control is disabled, then these two pins are not used.

The USB connection between the interface MCU and the PC can forward data sent from the nRF52840 processor to the PC. From the PC's point of view, this USB connection is behaving as a serial connection, with a virtual COM port. The virtual COM port is configurable, with a flexible baud rate setting up to 1 Mbps. It also supports Dynamic Hardware Flow Control (HWFC) handling if so configured.

From the perspective of experimenting with various multithreading coding patterns, the virtual COM port-based UART is valuable because it is the port used when the Zephyr kernel printk() function is used to send text strings to a PC console terminal. To a certain extent, the Zephyr RTOS printk() mimics the corresponding printk() used in Linux kernel programming. printk() is a printf()-like function that supports a subset of the printf() format string specifiers. From the application real-time performance point of view, it is worth remembering that the output of printk() is not deferred but is immediately sent to the console without any mutual exclusion or buffering and that printk() will not return until all the bytes of the message have been sent. Bearing this in mind, the use of printk() in time-critical applications is best avoided.

## Zephyr Logging Module

Another way of sending messages to a PC console (terminal window) is to make use of the Logger module. The Logger module's logging API provides a common interface to process messages issued by the developer code. Messages are passed through a frontend and are then processed by active backends. An advantage of working with the Logger module is that it supports deferred logging, which allows the more time-consuming aspects of message logging to be run when it is more convenient to do so, instead of processing and sending the log message immediately.

Additional features of the logging module include runtime filtering of messages, timestamping of messages, and a data dumping API. Zephyr RTOS logging borrows ideas from Linux kernel logging and syslog. Filtering is based on log message severity levels. The severity levels are summarized in Table 3-3.

### Table 3-3. Log message severity levels

| 1 (most severe) | Error | Severe error conditions | LOG_LEVEL_ERR |
| :--- | :--- | :--- | :--- |
| 2 | Warning | Conditions that should be taken care of | LOG_LEVEL_WRN |
| 3 | Info | Informational messages that require no action | LOG_LEVEL_INF |
| 4 (least severe) | Debug | Debugging messages | LOG_LEVEL_DBG |

Zephyr provides several “convenience” macros for sending log messages at different severity levels, LOG_INF, LOG_DBG, LOG_WRN, and LOG_ERR, used as shown in the following example:

```
LOG_INF("Count value %d", 2);
LOG_DBG("Debug I2C sensor value %d", 33);
LOG_WRN("Temp sensor reading HIGH");
LOG_ERR("Out of range setting given");
```

The Zephyr Logger module is similar to logging libraries provided with other embedded systems development environments such as, for example, the ESP32 logging library [4].

Zephyr also provides a set of LOG_HEXDUMP_X macros for dumping data as a sequence of hexadecimal byte values, where X can be DBG, INF, WRN, or ERR.

A LOG_HEXDUMP_X macro takes, as its three parameters, a pointer to the data to be dumped, the size of that data in bytes, and a description string to describe the data, for example:

```
uint8_t data[] = { 0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06,
                   0x07, 'H', 'e', 'l', 'l', 'o' };
```

```
LOG_HEXDUMP_INF(data, sizeof(data), "hexy hello");
```

The data displayed in the terminal window will be

```
00 01 02 03 04 05 06 07 48 65 6c 6c 6f
```

The Logger module can be configured either globally or on a per-module basis. Global logging settings apply to all modules. Module-specific logging configuration can be used to specify a module logging level (LOG_LEVEL_[level]) or to disable logging from that module by using the setting LOG_LEVEL_NONE. It is also possible to override logging levels globally. However, a global override can only be used to increase the logging level.

For a module to use the logger, it must specify a unique name and register itself with the logger. Where a module is made up of multiple source files, registration is performed in one file, but each module file has to declare the module name. The logging system API can be called by general application code. The “fine control” logging capabilities of the Zephyr Logger provide a useful set of logging tuning, management, and control mechanisms. It is up to the developer to devise effective policies for the debugging, monitoring, and troubleshooting task being tackled and to move from a global logging approach to a more “fine-grained” logging approach. Log messages automatically include a timestamp and report on what part of the application they come from. The importance of each message can be specified. This makes it possible to select, at compile time, which logging messages will be included in the binary. A program can contain various debug-level messages, and messages can be included or left out of the build based on setting a build time priority level. This can be done by setting the value of CONFIG_LOG_MAX_LEVEL in the Kconfig file. This is the maximal level that is compiled in, and lower-level messages will not be compiled into the code. At runtime, it is also possible to turn off the logging of certain messages by increasing the severity threshold.

The Zephyr logging architecture design is quite sophisticated. There are three main components, namely, a frontend, which is the application logging interface; the core component, which filters messages and routes them to a given backend, which may be a network interface to send log messages to a log server in the cloud. By adding a means to send commands to the running device remotely, there is also the possibility of dynamically controlling the level of logging based on the behavior of the system under various testing scenarios.
