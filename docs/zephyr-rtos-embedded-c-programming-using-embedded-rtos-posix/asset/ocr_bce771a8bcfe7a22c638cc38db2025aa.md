| Name | Type | Details |
| :--- | :--- | :--- |
| pinctrl-0 | phandles | Pin configuration/s for the first state. Content is specific to the selected pin controller driver implementation. |
| pinctrl-1 | phandles | Pin configuration/s for the second state. Content is specific to the selected pin controller driver implementation. |
| pinctrl-2 | phandles | Pin configuration/s for the third state. Content is specific to the selected pin controller driver implementation. |
| pinctrl-3 | phandles | Pin configuration/s for the fourth state. Content is specific to the selected pin controller driver implementation. |
| pinctrl-4 | phandles | Pin configuration/s for the fifth state. Content is specific to the selected pin controller driver implementation. |
| pinctrl-names | string-array | Names for the provided states. The number of names needs to match the number of states. |
| memory-regions | phandle-array | List of memory region phandles |
| memory-region-names | string-array | A list of names, one for each corresponding phandle in memory-region |

For the cs-gpios property, the GPIO port and pin number and flags for the chip select must be given, for example, in the following code snippet:

```
&spi3 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    cs-gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;
    mysensor: bme280@0 {
        compatible = "bosch, bme280";
        label = "BME280";
        reg = <0>;
    };
```