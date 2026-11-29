The example uses two ZBus channels: version_chan and sensor_data_chan, defined as shown in the next code snippet:

```
#include <stdint.h>
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>
#include <zephyr/sys/util_macro.h>
#include <zephyr/zbus/zbus.h>
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
ZBUS_CHAN_DEFINE (version_chan, /* Name */
struct version_msg, /* Message type */
NULL, /* Validator */
NULL, /* User data */
ZBUS_OBSERVERS_EMPTY, /* observers */
ZBUS_MSG_INIT(.major = 0, .minor = 1,
.build = 1023) /* Initial value major 0,
minor 1, build 1023 */
);
ZBUS_CHAN_DEFINE(sensor_data_chan, /* Name */
struct sensor_msg, /* Message type */
NULL, /* Validator */
NULL, /* User data */
ZBUS_OBSERVERS(fast_handler1_lis, fast_handler2_lis, fast_handler3_lis,
delay_handler1_lis, delay_handler2_lis, delay_handler3_lis,
thread_handler1_sub, thread_handler2_sub,
thread_handler3_sub), /* observers */
ZBUS_MSG_INIT(o) /* Initial value {o} */
);
```