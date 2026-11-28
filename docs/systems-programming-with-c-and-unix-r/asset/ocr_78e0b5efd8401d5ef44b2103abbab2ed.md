two's complement representation of an integer. From these examples, we can see that the fscanf() and fprintf() functions are doing extra operations besides the byte transfers. At the heart of both functions are calls to fread() and fwrite() to actually move the bytes after the desired byte manipulations have been completed.

The fwrite() function moves bytes from the program to a destination. For example:

```
#include <stdio.h>
main()
{
    FILE *fpt;
    char text[80];
    sprintf(text,"Forty-two 42 bytes of data on the wall...");
    fpt=fopen("data2.txt","w");
    fwrite(text,1,strlen(text),fpt);
    fclose(fpt);
}
```

Executing this code will produce a file data2.txt that is identical to the file data.txt from our original example. The parameters of the fwrite() function are identical to those in the fread() function. Note that this example uses the strlen() function to determine the number of cells in the array to send on the stream, which in this case is 40.

Using the fwrite() and fread() functions affords another advantage: it allows the programmer a simple way to check when the end of a file has been reached. The return value of both functions is an indicator of the number of bytes actually moved to the stream. For example:

```
#include <stdio.h>
main()
{
    FILE *fpt;
    char text[80];
    int bytes_read;
    fpt=fopen("data.txt","r");
    bytes_read=fread(text,1,170,fpt);
    printf("%d\n",bytes_read);
    fclose(fpt);
}
```

Assuming this code is stored in a file called demo2-fread.c, then compiling and executing it would produce the following output: