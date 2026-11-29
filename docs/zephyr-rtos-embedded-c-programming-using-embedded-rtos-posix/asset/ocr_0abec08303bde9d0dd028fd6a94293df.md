```
project(x_nucleo_iks01a2_sensorhub)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

and the overlay file for the project, which is to be found at zephyr\boards\shields\x_nucleo_iks01a2\x_nucleo_iks01a2.overlay its contents are shown as follows:

```
&arduino_i2c {
    hts221@5f {
        compatible = "st,hts221";
        reg = <0x5f>;
        label = "HTS221";
    };
    lps22hb-press@5d {
        compatible = "st,lps22hb-press";
        reg = <0x5d>;
        label = "LPS22HB";
    };
    lsm6dsl@6b {
        compatible = "st,lsm6dsl";
        reg = <0x6b>;
        label = "LSM6DSL";
        irq-gpios = <&arduino_header 10 GPIO_ACTIVE_
        HIGH>; /*D4*/
    };
    lsm303agr-magn@1e {
        compatible = "st,lis2mdl", "st,lsm303agr-magn";
        reg = <0x1e>;
        label = "LSM303AGR-MAGN";
        irq-gpios = <&arduino_header 3 GPIO_ACTIVE_
        HIGH>; /*A3*/
    };
};
```