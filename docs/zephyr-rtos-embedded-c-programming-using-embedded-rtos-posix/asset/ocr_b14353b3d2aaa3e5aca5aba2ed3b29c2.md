# # Working with Devices

The skills to master include knowing how to allocate and configure a device and how to create a device instance and use it in an application. For illustrative purposes, a scenario involving a Bosch BME280 environmental sensor and a nRF52840-based board will be considered. The BME280 is quite a versatile sensor and is a popular component in “weather station” projects. It is a humidity sensor that not only measures relative humidity but also barometric pressure and ambient temperature. It was developed for use in mobile applications and wearables where size and low power consumption are key design parameters. The humidity sensor has a low power consumption and has a high accuracy over a fairly wide temperature range.

An overlay file for working with the BME sensor could be written along the following lines:

```
```
&spi3 {
    compatible = "nordic,nrf-spin";
    status = "okay";
    cs-gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;
    mysensor: bme280@0 {
        compatible = "bosch, bme280";
        label = "BME280";
        reg = <0>;
        spi-max-frequency = <1000000>;
    };
};
```
```

Nodes in the devicetree are segmented by the kinds of hardware they describe. In this example, the spi3 node describes nordic, nrf-spin hardware. Nodes for different hardware elements will have different compatible properties. For example, in the case of mysensor: bme280, it is necessary to describe how the sensor device attached to the SPI bus is configured.