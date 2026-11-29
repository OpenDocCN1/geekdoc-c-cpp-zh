
## SDC and MMC Cards

SDC and MMC cards essentially consist of a flash memory array combined with an on-card (micro)controller inside. The flash memory operations such as reading, writing, erasing, wear levelling, and error handling and reporting take place inside the memory card. The transfer of data between the memory card and the host controller takes place as 512-byte data block transfers. In essence, it is possible, from the perspective of upper-layer software, to think of an SDC or MMC card as a kind of generic hard drive.

The block diagram in Figure 6-7 illustrates, schematically, the architecture of SDC and MMC cards.

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_290_0.png)

Figure 6-7. Schematic of architecture of SDC and MMC cards

## SD Card Support via SPI

Zephyr RTOS supports a number of SD card controllers and also provides support for interfacing SD cards over SPI. The drivers make use of the disk driver interface so that a file system can access the SD cards via the disk access API. Zephyr supports both standard and high-capacity SD cards.

The current Zephyr firmware does not support inserting or removing cards while the system is running, which means that the cards used must be present at boot time and must not be removed while the system is running.

The Zephyr SD Memory Card (SDMMC) subsystem is used transparently by the Zephyr RTOS disk driver API. It can also be used to access data in a memory card directly at the block level. The SDMMC subsystem uses the SD host controller API to communicate with an attached SD card.

To build an application that accesses an SD card via SPI, it is necessary to add an appropriate fragment to the devicetree that will add an SD card node to the given processor SPI interface. An introduction to devicetree configuration is given in a following chapter. The devicetree snippet shown shows setting up pin PA27 for chip select and running the SPI bus at 24 MHz once the SD card has been initialized:

```
&spi1 {
    status = "okay";
    cs-gpios = <&porta 27 GPIO_ACTIVE_LOW>;

    sdhc0: sdhc@0 {
        compatible = "zephyr,sdhc-spi-slot";
        reg = <0>;
        status = "okay";
    };
}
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

## Zephyr RTOS Disk Access API

The config option is CONFIG_DISK_ACCESS.

The API has a function for initialization prior to making any IO calls, int disk_access_init(const char *pdrv) where pdrv is the disk name.

There is also a function for retrieving disk status, int disk_access_status(const char *pdrv).

The function that reads data from the disk to a memory buffer is int disk_access_read(const char *pdrv, uint8_t *data_buf, uint32_t start_sector, uint32_t num_sector) where pdrv is the disk name, data_buf is a pointer to the memory buffer into which to put the data that is read, start_sector is the starting disk sector to read from, and num_sector is the number of disk sectors to be read.

The corresponding write function is

```
int disk_access_write(const char *pdrv, const uint8_t
*data_buf,
uint32_t start_sector, uint32_t num_sector)
```

There is also an ioctl function int disk_access_ioctl(const char *pdrv, uint8_t cmd, void *buff) that can be used for getting disk parameters and configuring disk parameters.

## Zephyr File System API

The Zephyr RTOS file system API is based on the concept of a Virtual Filesystem Switch (VFS), which is used by applications to mount multiple file systems at different mount points such as /fatfs and /lfs, for example.

The mount point is a data structure that contains the information required to instantiate, mount, and operate on a file system. The File System Switch decouples the application from having to directly access the specific API of a given file system. In Zephyr, the file system implementation or library is plugged into or pulled out through a file system registration API. A file system implementation has a globally unique integer identifier. FS_TYPE_EXTERNAL_BASE is used to avoid clashes with in-tree identifiers.

```
int fs_register(int type, const struct fs_file_system_t *fs);
int fs_unregister(int type, const struct fs_file_system_t *fs);
```

The mount point is used as the disk volume name, and it is this which is used by the file system library when formatting or mounting a disk. A file system is declared as shown in the following code snippet:

```
static struct fs_mount_t mp = {
.type = FS_FATFS,
.mnt_point = FATFS_MNTP,
   .fs_data = &fat_fs,
};
```

Here, FS_FATFS is the file system type such as FatFs or LittleFS; for example, FATFS_MNTP is the mount point at which the file system will be mounted, and fat_fs is the file system data that is used by the fs_mount() API.

The Zephyr file system API is very similar to the standard POSIX file system API. The handle to access a given filesystem is a pointer to a data structure of type struct fs_file_t, and it is initialized, prior to first use, with fs_file_t_init().

```
static inline void fs_file_t_init(struct fs_file_t *zfp)
```

For file directories, a struct fs_dir_t type variable is initialized with fs_dir_t_init() prior to calling fs_opendir().

```
static inline void fs_dir_t_init(struct fs_dir_t *zdp)
```

A file is referred to via a struct fs_file_t instance and is opened/ created with fs_open() and associated with a data stream.

```
int fs_open(struct fs_file_t *zfp, const char *file_name, fs_mode_t flags)
```

The flags can be 0 or a binary combination of one or more of FS_O_READ open for read, FS_O_WRITE open for write, FS_O_RDWR open for read/ write (FS_O_READ | FS_O_WRITE), FS_O_CREATE to create a file if it does not exist, and FS_O_APPEND to move to the end of the file before each write. If flags are set to 0, the function will attempt to open an existing file with no read/write access; this may be used to, for example, check if the file exists.

fs_open() returns 0 on success, -EBUSY if the file is already in use, -EINVAL if the file name is invalid, -EROFS if trying to open a read-only file for writing, or attempting to create a file on a system that has been mounted with the FS_MOUNT_FLAG_READ_ONLY flag. -ENOENT if the file path is not possible (because of a bad mount point for example), -ENOTSUP if not implemented by an underlying file system driver. Negative errno codes are dependent on the file system backend being used. A file is closed using int fs_close(struct fs_file_t *zfp) and unlinked/deleted using int fs_unlink(const char *path).

Files and directories can be renamed using int fs_rename(const char *from, const char *to).

The source path (from) can refer to either a file or a directory. All intermediate directories in the destination path must already exist. If the source path refers to a file, the destination path must contain a full file name path, not just the new parent directory. Where an object already exists at the specified destination path, it will be unlinked prior to the renaming operation taking effect (i.e., the preexisting file at the destination location is deleted). In Zephyr RTOS (currently), files cannot be moved between different mount points.

fs_read() is used to read data from a file:

```
ssize_t fs_read(struct fs_file_t *zfp, void *ptr, size_t size)
```

fs_read() reads up to size bytes of data to ptr pointed buffer and returns number of bytes read, and the return value, the number of bytes actually read, may be less than the number of bytes requested if fewer bytes were available at the time of the read request.

Data is written to a file with fs_write():

```
ssize_t fs_write(struct fs_file_t *zfp, const void *ptr,
size_t size)
```

The return value is the number of bytes actually written. If a negative value is returned from the function, the file pointer has not been advanced, and if the function returns a non-negative number that is lower than size (the number of bytes to be written), then the global errno variable should be checked for an error code, as the device may not have sufficient free space for storing all of the data to be written.

Conceptually, a file can be thought of as a large array of bytes, and when traversing a file, a (conceptual) cursor tracks the current position in the file. The fs_seek() function is used to move the cursor to a new file location.

```
int fs_seek(struct fs_file_t *zfp, off_t offset, int whence)
```

The offset is added to file position based on the whence parameter, which can be one of FS_SEEK_SET for the beginning of the file, FS_SEEK_CUR for the current position, and FS_SEEK_END for the end of the file. fs_tell() can be used to retrieve the current file position, off_t fs_tell(struct fs_file_t *zfp).

There is also an fs_truncate() function that can be used to truncate or extend an open file to some given size.

```
int fs_truncate(struct fs_file_t *zfp, off_t length)
```

The fs_sync() function can be used to flush cached write data buffers of an open file.

```
int fs_sync(struct fs_file_t *zfp)
```

A typical use case is to make sure that data gets written to the storage media immediately, for example, to avoid data loss should the power be removed unexpectedly.
