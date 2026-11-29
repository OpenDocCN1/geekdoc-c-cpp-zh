```
Example of flash device and its partitions:
flash@80000000 {
    #address-cells = <1>;
    #size-cells = <1>;
    partitions {
        partition@0 { /* ... */ };
        partition@200000 { /* ... */ };
        ... ;
    };
};
};
```

# **Figure 9-7.** Devicetree fragment describing flash partitions

Physical flash memory has a starting address. Thus, a node named flash@80000000 represents a flash device whose physical start address is 0x80000000. The partition components for fixed flash memory partitions are identified by providing the offset from the start address. In the preceding example, the node named partition@0 is a partition with offset 0 from the start of its flash device. The base address of this partition is therefore 0x80000000. Similarly, the base address of a node named partition@200000 is 0x80200000.

The compatible property can be used to represent the name of the hardware device represented by a given node. A standard format for the compatible string property value consists of a starting vendor name followed by a comma, followed by the name of the device part ("vendor,device"), for example, "avago,apds9960", or a sequence of such strings, for example, "ti,hdc" and "ti,hdc1010". The vendor part is, usually, an abbreviated name of the vendor. In the Zephyr distribution, the file dts/bindings/vendor-prefixes.txt contains a list of generally accepted vendor names. The device part is the one used in the data sheet for that device. In the case of generic hardware values such as "gpio-keys", "mmio-sram" or "fixed-clock" can be used.

The importance of the compatible property is that it can be used to find the correct bindings for a particular node. Device drivers use devicetree.h to find nodes with relevant compatibles, to determine the actual hardware to manage. The compatible property can have multiple values. Additional