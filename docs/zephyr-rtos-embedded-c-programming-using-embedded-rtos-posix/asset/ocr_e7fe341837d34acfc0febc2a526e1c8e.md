The corresponding write function is

```
int disk_access_write(const char *pdrv, const uint8_t
*data_buf,
uint32_t start_sector, uint32_t num_sector)
```

There is also an ioctl function int disk_access_ioctl(const char
*pdrv, uint8_t cmd, void *buff) that can be used for getting disk
parameters and configuring disk parameters.

# Zephyr File System API

The Zephyr RTOS file system API is based on the concept of a Virtual
Filesystem Switch (VFS), which is used by applications to mount multiple
file systems at different mount points such as /fatfs and /lfs, for
example.

The mount point is a data structure that contains the information
required to instantiate, mount, and operate on a file system. The
File System Switch decouples the application from having to directly
access the specific API of a given file system. In Zephyr, the file system
implementation or library is plugged into or pulled out through a file
system registration API. A file system implementation has a globally
unique integer identifier. FS_TYPE_EXTERNAL_BASE is used to avoid clashes
with in-tree identifiers.

```
int fs_register(int type, const struct fs_file_system_t *fs);
int fs_unregister(int type, const struct fs_file_system_t *fs);
```

The mount point is used as the disk volume name, and it is this which
is used by the file system library when formatting or mounting a disk.
A file system is declared as shown in the following code snippet:

```
static struct fs_mount_t mp = {
.type = FS_FATFS,
```