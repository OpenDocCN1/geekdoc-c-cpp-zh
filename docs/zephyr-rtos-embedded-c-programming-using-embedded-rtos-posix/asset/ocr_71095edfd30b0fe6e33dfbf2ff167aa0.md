```
```
};
i2c-bus@0 {
    /* ... some compatible with 'bus: i2c', etc. .... */
    sensor@79 {
        compatible = "manufacturer,sensor";
        reg = <79>;
        /* ... */
    };
};
```
```

In a scenario such as this, it is possible for there to be two separate binding files that match these individual sensor nodes, even though they have the same compatible, for example:

```
```
# manufacturer,sensor-spi.yaml,
# which matches sensor@0 on the SPI bus:
compatible: "manufacturer,sensor"
on-bus: spi
# manufacturer,sensor-i2c.yaml,
# which matches sensor@79 on the I2C bus:
compatible: "manufacturer,sensor"
properties:
    uses-clock-stretching:
        type: boolean
        required: false
on-bus: i2c
```
```

Only sensor@79 can have a use-clock-stretching property. The bus-sensitive logic ignores the file manufacturer,sensor-i2c.yaml when searching for a binding for sensor@0.