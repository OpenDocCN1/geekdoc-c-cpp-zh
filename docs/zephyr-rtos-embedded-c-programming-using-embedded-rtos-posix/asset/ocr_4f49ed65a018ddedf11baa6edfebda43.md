```
label = "SDHC_0";
mmc {
    compatible = "zephyr,sdmmc-disk";
    status = "okay";
    label = "SDMMC_0";
};
spi-max-frequency = <24000000>;
};
};
```

With a correct devicetree configuration, when the application is built, the SD card will be detected and initialized by the filesystem driver automatically when the board boots.

# Zephyr RTOS Disk Access API

The config option is CONFIG_DISK_ACCESS.

The API has a function for initialization prior to making any IO calls, int disk_access_init(const char *pdrv) where pdrv is the disk name.

There is also a function for retrieving disk status, int disk_access_status(const char *pdrv).

The function that reads data from the disk to a memory buffer is int disk_access_read(const char *pdrv, uint8_t *data_buf, uint32_t start_sector, uint32_t num_sector)

where pdrv is the disk name, data_buf is a pointer to the memory buffer into which to put the data that is read, start_sector is the starting disk sector to read from, and num_sector is the number of disk sectors to be read.