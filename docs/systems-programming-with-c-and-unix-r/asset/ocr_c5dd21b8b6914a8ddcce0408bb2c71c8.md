# 5.1 • Streams

An I/O transaction occurs when a program receives bytes from a source or sends bytes to a destination. Example sources that send bytes to a program include a keyboard, mouse, file, and sensor. Example destinations to which a program sends bytes include a display, file, printer, and actuator. Programs can also send bytes to other programs, acting as sources or destinations.

Most modern operating systems, including Unix, use the stream model to control I/O. In this model, any input or output transaction can be viewed as a flow of bytes from a source to a destination. The flow of bytes is commonly referred to as a stream. The operating system creates and manages streams based upon the function calls made by the program. The program has some control over how the stream is operated, but in general it is managed by the operating system.

An I/O connection can be established using the fopen() function. For example, consider the following code:

```
FILE *fpt;
fpt=fopen("output.txt","w");
fprintf(fpt,"This is a test.");
fclose(fpt);
```

Figure 5.1 shows a step-by-step diagram of the process. When fopen() is called, a stream connection is established between the program and the file. When fprintf() is called, bytes are passed along the stream from the program to the file. When fclose() is called, the stream connection is broken. As we will see in Section 5.5, all I/O transactions use streams in the same manner.

# 5.1.1 Transporting Bytes on Streams

There are several functions that can be used to transport bytes on streams. These include the familiar fprintf() and fscanf() functions. For example:

```
#include <stdio.h>
main()
{
FILE *fpt;
fpt=fopen("data.txt","w");
fprintf(fpt,"Fortytwo 42 bytes of data on the wall...");
fclose(fpt);
}
```