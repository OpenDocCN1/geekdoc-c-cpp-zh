# CHAPTER 11 UNDERSTANDING AND USING THE ZEPHYR ZBUS IN APPLICATION DEVELOPMENT

```
#include <stdint.h>
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>
#include <zephyr/zbus/zbus.h>
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
struct version_msg {
    uint8_t major;
    uint8_t minor;
    uint16_t build;
};
struct acc_msg {
    int x;
    int y;
    int z;
};
```

One of the message types provides version and build information; the other message provides accelerometer sensor reading information.

The three channels involved in this example are version_chan for use with version information, acc_data_chan for use with accelerometer sensor reading information, and simple_chan, which is a hard channel because it has a validator. The data type for simple_chan is int.

These are defined as shown in the next code snippet:

```
ZBUS_CHAN_DEFINE(version_chan,
    /* Name */
    struct version_msg, /* Message type */
    NULL, /* Validator */
    NULL, /* User data */
    ZBUS_OBSERVERS_EMPTY, /* observers */
    ZBUS_MSG_INIT(.major = 0, .minor = 1,
        .build = 2) /* Initial value major 0,
        minor 1, build 2 */
);
```