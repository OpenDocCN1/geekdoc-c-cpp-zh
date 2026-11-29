# INTRODUCTION

The system administrator may take backup of system files and user files but the individual user can take back up of their own files. The Unix provides a command calledtar to take the backup. Before taking the backup, the disk to which we take the backup must be formatted.

The disk formats in UNIX are not same as in the other operating systems. All the disks used on a UNIX machine, must be formatted under UNIX only. Once formatted, it can be used in two ways in UNIX.

We can create a file system on the floppy disk and use it as if it is a directory on the hard disk. To do this we have to do two things. Firstly, we have to establish a file system on it using mkfs command. Secondly we have to mount this file system at a specific place on the file system of our hard disk.

we access the floppy disk using the 'raw access' method which doesn't require creation of a file system on the floppy. This method is generally used during backing-up of files.

# FORMATTING

To understand and interface with the different types of disks there are several files present in the /dev directory. These files are named as per the capacity and type of disks they intend to interact with. For a 1.2 MB, double sided, 96 tracks per inch floppy disk there is a file called rfd096ds15. Here 'rfd' stands for raw floppy disk. 0 for floppy in drive A, 96 for tracks per inch, 'ds' for double sided and 15 for number of sectors per track.

To format a floppy disk of 1.2MB, double sided, 96 tracks per inch, 15 sectors per track and the disk present in A drive, the command is

```
$format /dev/rfd096ds15
```

To format a floppy disk of 1.44MB, double sided, 135 tracks per inch and 18 sectors per track, the command is

```
$format /dev/rfd1135ds18
```

If we skip the device name, the format command reads the device value specified in the etc/default/format file.

```
$cat /etc/default/format
VERIFY=Y
DEVICE=/dev/rfd096ds15
$
```