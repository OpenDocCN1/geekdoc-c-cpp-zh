

## SDC 和 MMC 卡

SDC 和 MMC 卡本质上由闪存阵列与卡内（微）控制器组合而成。闪存操作（如读取、写入、擦除、磨损均衡以及错误处理和报告）在内存卡内部进行。内存卡与主机控制器之间的数据传输以 512 字节数据块传输的方式进行。本质上，从上层软件的角度来看，可以将 SDC 或 MMC 卡视为一种通用硬盘。

图 6-7 的框图以示意图方式说明了 SDC 和 MMC 卡的架构。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_290_0.png)

图 6-7. SDC 和 MMC 卡架构示意图

## 通过 SPI 的 SD 卡支持

Zephyr RTOS 支持多种 SD 卡控制器，并提供通过 SPI 连接 SD 卡的支持。驱动程序使用磁盘驱动程序接口，以便文件系统可以通过磁盘访问 API 访问 SD 卡。Zephyr 支持标准和高容量 SD 卡。

当前 Zephyr 固件不支持在系统运行时插入或移除卡，这意味着所使用的卡必须在启动时存在，且在系统运行期间不得移除。

Zephyr SD 存储卡（SDMMC）子系统由 Zephyr RTOS 磁盘驱动程序 API 透明使用。它也可用于直接在块级访问内存卡中的数据。SDMMC 子系统使用 SD 主机控制器 API 与连接的 SD 卡进行通信。

要构建通过 SPI 访问 SD 卡的应用程序，需要向设备树添加适当的片段，以在给定处理器 SPI 接口上添加 SD 卡节点。设备树配置简介将在后续章节中介绍。所示设备树片段展示了将引脚 PA27 设置为片选，并在 SD 卡初始化后以 24 MHz 运行 SPI 总线：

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

使用正确的设备树配置，当应用程序构建完成后，SD 卡将在开发板启动时由文件系统驱动程序自动检测和初始化。

## Zephyr RTOS 磁盘访问 API

配置选项为 CONFIG_DISK_ACCESS。

API 提供一个在进行任何 IO 调用之前进行初始化的函数，int disk_access_init(const char *pdrv)，其中 pdrv 为磁盘名称。

还有一个用于获取磁盘状态的函数，int disk_access_status(const char *pdrv)。

从磁盘读取数据到内存缓冲区的函数是 int disk_access_read(const char *pdrv, uint8_t *data_buf, uint32_t start_sector, uint32_t num_sector)，其中 pdrv 为磁盘名称，data_buf 是指向用于存放读取数据的内存缓冲区的指针，start_sector 是要读取的起始磁盘扇区，num_sector 是要读取的磁盘扇区数量。

对应的写入函数是

```
int disk_access_write(const char *pdrv, const uint8_t
*data_buf,
uint32_t start_sector, uint32_t num_sector)
```

还有一个 ioctl 函数 int disk_access_ioctl(const char *pdrv, uint8_t cmd, void *buff)，可用于获取磁盘参数和配置磁盘参数。

## Zephyr 文件系统 API

Zephyr RTOS 文件系统 API 基于虚拟文件系统切换（Virtual Filesystem Switch，VFS）的概念，应用程序使用它在不同的挂载点（例如 /fatfs 和 /lfs）上挂载多个文件系统。

挂载点是一个包含实例化、挂载和操作文件系统所需信息的数据结构。文件系统切换使应用程序无需直接访问给定文件系统的特定 API。在 Zephyr 中，文件系统实现或库通过文件系统注册 API 插入或移除。文件系统实现具有一个全局唯一的整数标识符。FS_TYPE_EXTERNAL_BASE 用于避免与内核标识符冲突。

```
int fs_register(int type, const struct fs_file_system_t *fs);
int fs_unregister(int type, const struct fs_file_system_t *fs);
```

挂载点用作磁盘卷名，文件系统库在格式化或挂载磁盘时使用它。文件系统按以下代码片段所示声明：

```
static struct fs_mount_t mp = {
.type = FS_FATFS,
.mnt_point = FATFS_MNTP,
   .fs_data = &fat_fs,
};
```

这里，FS_FATFS 是文件系统类型（如 FatFs 或 LittleFS）；例如，FATFS_MNTP 是文件系统将被挂载的挂载点，fat_fs 是 fs_mount() API 使用的文件系统数据。

Zephyr 文件系统 API 与标准 POSIX 文件系统 API 非常相似。访问给定文件系统的句柄是指向类型为 struct fs_file_t 的数据结构的指针，在首次使用前，需使用 fs_file_t_init() 进行初始化。

```
static inline void fs_file_t_init(struct fs_file_t *zfp)
```

对于文件目录，在调用 fs_opendir() 之前，使用 fs_dir_t_init() 初始化类型为 struct fs_dir_t 的变量。

```
static inline void fs_dir_t_init(struct fs_dir_t *zdp)
```

文件通过 struct fs_file_t 实例引用，并使用 fs_open() 打开/创建并与数据流关联。

```
int fs_open(struct fs_file_t *zfp, const char *file_name, fs_mode_t flags)
```

flags 可以是 0，也可以是以下一个或多个标志的二进制组合：FS_O_READ（以读方式打开）、FS_O_WRITE（以写方式打开）、FS_O_RDWR（以读/写方式打开，即 FS_O_READ | FS_O_WRITE）、FS_O_CREATE（如果文件不存在则创建文件）和 FS_O_APPEND（在每次写入前移动到文件末尾）。如果 flags 设置为 0，函数将尝试以无读/写访问权限打开现有文件；例如，这可用于检查文件是否存在。

fs_open() 成功时返回 0，如果文件已被占用则返回 -EBUSY，如果文件名无效则返回 -EINVAL，如果尝试以写方式打开只读文件，或尝试在使用 FS_MOUNT_FLAG_READ_ONLY 标志挂载的系统上创建文件则返回 -EROFS。如果文件路径不可能（例如由于挂载点不正确）则返回 -ENOENT，如果底层文件系统驱动程序未实现则返回 -ENOTSUP。负值 errno 代码取决于所使用的文件系统后端。文件使用 int fs_close(struct fs_file_t *zfp) 关闭，并使用 int fs_unlink(const char *path) 取消链接/删除。

文件和目录可以使用 int fs_rename(const char *from, const char *to) 重命名。

源路径（from）可以指向文件或目录。目标路径中的所有中间目录必须已存在。如果源路径指向文件，目标路径必须包含完整的文件名路径，而不仅仅是新的父目录。如果指定的目标路径已存在对象，则在重命名操作生效之前将先取消链接（即删除目标位置的预先存在的文件）。在 Zephyr RTOS（当前版本）中，文件不能在不同挂载点之间移动。

fs_read() 用于从文件读取数据：

```
ssize_t fs_read(struct fs_file_t *zfp, void *ptr, size_t size)
```

fs_read() 最多读取 size 字节数据到 ptr 指向的缓冲区，并返回实际读取的字节数。返回值（实际读取的字节数）可能少于请求的字节数，如果读取请求时可用字节较少的话。

使用 fs_write() 将数据写入文件：

```
ssize_t fs_write(struct fs_file_t *zfp, const void *ptr,
size_t size)
```

返回值是实际写入的字节数。如果函数返回负值，文件指针未前移；如果函数返回的非负数小于 size（要写入的字节数），则应检查全局 errno 变量以获取错误代码，因为设备可能没有足够的可用空间来存储所有要写入的数据。

从概念上讲，文件可以看作是一个大的字节数组，在遍历文件时，（概念上的）光标跟踪文件中的当前位置。fs_seek() 函数用于将光标移动到文件的新位置。

```
int fs_seek(struct fs_file_t *zfp, off_t offset, int whence)
```

偏移量基于 whence 参数添加到文件位置，whence 可以是 FS_SEEK_SET（文件开头）、FS_SEEK_CUR（当前位置）或 FS_SEEK_END（文件末尾）。fs_tell() 可用于获取当前文件位置，off_t fs_tell(struct fs_file_t *zfp)。

还有一个 fs_truncate() 函数，可用于将打开的文件截断或扩展到给定大小。

```
int fs_truncate(struct fs_file_t *zfp, off_t length)
```

fs_sync() 函数可用于刷新打开文件的缓存写入数据缓冲区。

```
int fs_sync(struct fs_file_t *zfp)
```

典型用例是确保数据立即写入存储介质，例如，以防止意外断电时发生数据丢失。

