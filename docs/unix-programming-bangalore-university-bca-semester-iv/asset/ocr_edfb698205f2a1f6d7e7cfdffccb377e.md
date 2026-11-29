$format

This indicates that if we issue the format command without mentioning the device name it would format the disk related to the file /dev/rfd096ds15.

After format, if the system has to verify the formatted track, we can specify the - v option

$format -v /dev/rfd096ds15

# MAKING FILE SYSTEM

A file system can be created on a formatted floppy disk using the **mkfs** command. This command can be used only by superuser.

```
# /etc/mkfs /dev/rfd096ds15 2400:600
mkfs: default type (AFS) used
bytes per logical block =1024
total logical blocks = 1200
total inodes = 608
gap (physical blocks) =7
cylinder size (physical blocks) = 400
cluster size = 16
mkfs: Available blocks = 1157
#
```

# is promt for the system administrator.

mkfs takes a device name as its argument and crates a file system on that device. By default it crates a Acer File System. In the above command 2400 stands for the numbers of 1024 KB blocks that may be present on the disk and 600 stands for the number of inodes that we want to create in the file system. usually this number is one fourth of the number of blocks.

# CHECKING THE DISK SPACE

df – summarize disk block and file usage

df is used to report the number of disk blocks and inodes used and free for each file system.

**Syntax:** df [options] [resource]

**du** – report disk space in use