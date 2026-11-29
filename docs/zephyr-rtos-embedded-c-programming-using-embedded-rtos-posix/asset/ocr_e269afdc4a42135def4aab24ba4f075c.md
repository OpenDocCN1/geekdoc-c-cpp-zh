```
#endif
#ifdef CONFIG_LSM6DSL_TRIGGER
    printk("%d: lsm6dsl acc trig %d\n",
           cnt++, lsm6dsl_trig_cnt);
#endif
    k_sleep(K_MSEC(2000));
}
}
}
```

# Summary

This chapter introduced the Zephyr RTOS device driver model and the key role played in it by devicetrees. The devicetree syntax was reviewed and also the use of binding files (which are written in YAML syntax) to describe the rules to be obeyed by the devicetree contents, including data types. The process of generating the devicetree-based device header files and how these are used in actual applications was reviewed. The basics of the I2C and SPI protocols were reviewed, and, finally, an example involving an application using an actual I2C sensor device was explored.

# References

+   1. By Em3rgent0rdr – Own work, CC0 https://commons.wikimedia.org/w/index.php?curid=134759387
+   2. www.electronicshub.org/how-to-use-i2c-in-stm32f103c8t6/
+   3. https://github.com/devicetree-org/devicetree-specification/releases/download/v0.4-rc1/devicetree-specification-v0.4-rc1.pdf