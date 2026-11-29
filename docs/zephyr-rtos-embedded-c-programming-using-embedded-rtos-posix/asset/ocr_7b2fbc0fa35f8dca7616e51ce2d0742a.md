```
```
lsm303agr-accel@19 {
    compatible = "st,lis2dh", "st,lsm303agr-accel";
    reg = <0x19>;
    label = "LSM303AGR-ACCEL";
    irq-gpios = <&arduino_header 3 GPIO_ACTIVE_
                 HIGH>; /*A3*/
};
});
};
```
```

The zephyr\drivers\sensor\lsm6dsl directory contains the driver code for the lsm6dsl. It contains .h files and .c files for sensor functionality, SPI functionality, I2C functionality, and I2C hub functionality. Studying this code is best done with the corresponding data sheet (which weighs in at 114 pages of technical detail) to hand [7] and is not covered here. The application code file main.c is shown in the following. It follows the classical embedded system application programming pattern of first initializing the system and then entering an infinite data acquisition and display loop.

```
```
#include <zephyr.h>
#include <device.h>
#include <drivers/sensor.h>
#include <stdio.h>
#include <sys/util.h>
#ifdef CONFIG_LSM6DSL_TRIGGER
static int lsm6dsl_trig_cnt;
static void lsm6dsl_trigger_handler(const struct device *dev,
                                    struct sensor_trigger *trigger) {
    sensor_sample_fetch_chan(dev, SENSOR_CHAN_ALL);
    lsm6dsl_trig_cnt++;
}
#endif
```
```