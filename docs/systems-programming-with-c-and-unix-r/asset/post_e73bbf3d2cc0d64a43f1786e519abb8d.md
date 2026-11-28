
```text
ahover@video> gcc -o ls1 ls1.c
ahover@video> ls1
..
data.txt
fileseek.c
ls1
ls1.c
ahover@video>
```

The function opendir() opens the given directory table (also called a directory stream). The function readdir() reads an entry from the directory table. The system maintains a directory pointer that is automatically advanced to the next directory entry subsequent to a read. This behavior is similar to how a file pointer is advanced subsequent to the reading or writing of bytes to a file. Each directory entry contains a filename as well as other organizational information, such as whether the filename is a regular file or a directory. Finally, the function closedir() is used to close access to the directory.

## 5.5 Devices

One of the neat aspects of Unix is that any peripheral, device, or piece of hardware connected to the computing system can be accessed as though it were a file. This concept is often referred to as “file-based I/O.” An I/O transaction with a device is handled similarly to an I/O transaction with a file. They both make use of streams and buffers, and they both use the same I/O functions.

The following example shows how fopen() can be used to establish an I/O connection to a terminal display through the device’s filename /dev/pts/1:

```c
#include <stdio.h>
main()
{
FILE *fpt;
fpt=fopen("/dev/pts/1", "w");
fprintf(fpt,"Hello terminal.");
fclose(fpt);
}
```

Assuming that code is stored in a file called fopen-term.c, then compiling and executing it will produce the following result:

```text
ahover@video> gcc -o fopen-term fopen-term.c
ahover@video> fopen-term
Hello terminal.
ahover@video>
```

The exact name of the terminal display will depend upon the system, and how many terminals are currently running. In order to determine the name of a terminal display, one can run the tty program at the prompt. For example:

```text
ahover@video> tty
/dev/pts/1
ahover@video>
```

The example above can be modified accordingly using the discovered terminal display name.

The following example shows how fopen() can be used to establish an I/O connection to a mouse through the device's filename /dev/psaux:

```c
#include <stdio.h>
main()
{
FILE *fpt;
int c,buf[4];

fpt=fopen("/dev/psaux","r");
while (1)
{
c=fread(buf,4,1,fpt);
printf("Read %d bytes: %d\n",c,buf[0]);
}
fclose(fpt);
}
```

Assuming that code is stored in a file called fopen-mouse.c, then compiling and executing it will produce something like the following result:

```text
root@video> gcc -o fopen-mouse fopen-mouse.c
root@video> fopen-mouse
Read 1 bytes: 65537
Read 1 bytes: 130856
Read 1 bytes: 65064
Read 1 bytes: 130856
Read 1 bytes: 130600
... [CTRL-C] ...
root@video>
```

Running this example requires some care. First, the exact name of the mouse may differ depending on the system; a common practice is to link the filename /dev/mouse to whatever device filename is actually used for the mouse. Second, the user typically must be root to run the program. The mouse device filename will typically have file permissions set so that only the root user can access it. Finally, the user must move the mouse to see something like the output shown above. Each time a mouse button is clicked, or the mouse is moved, a stream of bytes should appear. The purpose of this example is not to decode or understand the byte values but simply to demonstrate how a stream connection can be made to a mouse.

The directory /dev is normally used to store filenames for all the devices that the computing system might want to access. There are often literally thousands of filenames in that directory. Many of them are simply reserved in case a particular device is connected to the computing system, at which time it becomes accessible through its related device filename. Sometimes a single device may have multiple device filenames associated with it, where each filename provides access to a different part of the device. For example, it is common practice to access a hard drive through the filename /dev/hda, and to access its individual partitions through the filenames /dev/hda1, /dev/hda2, and so forth.

### 5.5.1 Device Drivers

A device driver is a set of functions used to access a device. These functions include custom versions of open(), close(), read(), write(), seek(), and a small handful of others. The functions associated with a particular device are executed when the device is accessed through its device filename.

Determining which functions to execute is controlled by something called the major device number. The major device number of a particular device filename can be seen by looking at the full file information for the given filename. For example:

```text
ahover@video> ls -l /dev/hda
brw-rw---- root disk 3, 0 Aug 30 2001 /dev/hda
ahover@video> ls -l /dev/psaux
crw------- root root 10, 1 May 27 14:58 /dev/psaux
ahover@video>
```

For these filenames, notice that the column in the middle that is usually used to report the size of the file shows something different. For the file /dev/hda, part of the file listing reports "3, 0," and for the file /dev/psaux, part of the file listing reports "10, 1." For each of these number pairs, the first number is the major device number. It tells the operating system which set of device driver functions to use to access the device. When the device driver is introduced to the system (either during kernel compilation, or as a dynamically loaded module similar to the concept of “plug and play”), it must register a major device number. It is through this mechanism that a program can use a device filename to access the appropriate functions for interacting with the device.

The second number in each number pair is the minor device number. It is used to provide a unique ID for multiple device filenames that use the same device driver functions. For example, a system may have more than one hard drive of the same type connected to it. In order to allow access to both hard drives, each drive would use a different device filename with the same major device number but with a different minor device number.

Device drivers can seem complicated until a programmer attains some familiarity with them. The intent of this chapter was to provide a general understanding of how I/O works, including I/O with devices. In this context, the most important thing to remember is that devices are accessed just like files, and that device drivers are nothing more than a set of functions customized to each device. For further discussion, the interested reader is directed to the excellent book Linux Device Drivers, 3rd ed., J. Corbet, A. Rubini, and G. Kroah-Hartman, O’Reilly, 2005.

## Questions and Exercises

- 1. Write out the file contents for out.txt as produced by the following code. Give specific byte values. How many total bytes will the file contain at the end of execution?

```c
#include <stdio.h>
main()
{
 FILE *fpt;
 int x;

 fpt=fopen("out.txt", "w");
 for (x=0; x<15; x+=2)
 fprintf(fpt, "%2d ",x);
 fclose(fpt);
}
```

- 2. Write out the file contents for out2 as produced by the following code. Give specific values to bytes or ranges of bytes. The values of the same variable are being written using fprintf() and then fwrite(). How many bytes are written by each, and which is more efficient?

```c
#include <stdio.h>
main()
{
    FILE *fpt;
    struct frog {
        float d;
        int x;
    } henry;
    henry.d=12.73;
    henry.x=81925;
    fpt=fopen("out2","w");
    fprintf(fpt,"%7.2f %7d\n",henry.d,henry.x);
    fwrite(&henry,sizeof(struct frog),1,fpt);
    fclose(fpt);
}
```

- 3. Write out the memory map and file contents for the following code, providing all values at the end of execution. What is the exact output produced by this program?

```c
#include <stdio.h>
main()
{
    double testd;
    int testi;
    FILE *fpt;
    struct frog {
        double *x,y;
    };
    struct frog turtle,*apple,tv[3];
    testi=21;
    apple=&turtle;
    turtle.y=5.2;
    fpt=fopen("out3","w");
    fwrite(apple,sizeof(struct frog),1,fpt);
    fclose(fpt);
}
```
