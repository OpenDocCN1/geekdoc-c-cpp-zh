The value of the file pointer, and hence its location, can be manipulated by the fseek() function. The fseek() function moves the file pointer to a new value without reading or writing any data on the stream. The current value of the file pointer can be obtained using the ftell() function. The following code demonstrates the use of both these functions:

```
#include <stdio.h>
int main(int argc,char *argv[])
{
    FILE    *fpt;
    char    byte;
    long int where,move;

    if (argc != 2)
    {
        printf("Usage: fileseek filename\n");
        exit(0);
    }
    if ((fpt=fopen(argv[1],"r*")) == NULL)
    {
        printf("Unable to open %s for reading\n",argv[1]);
        exit(0);
    }

    while (1)
    {
        where=ftell(fpt);    /* where is file pointer? */
        fread(&byte,1,1,fpt);    /* moves fpt ahead one byte */
        fseek(fpt,-1,SEEK_CUR); /* back up one byte * /
        printf("Byte %d: %d (%c)\n",where,byte,byte);
        printf("Enter # bytes (+ or -) to move, or 0 to quit: ");
        scanf("%d",&move);
        if (move == 0)
            break;
        fseek(fpt,move,SEEK_CUR); /* move to desired byte */
    }
    fclose(fpt);
}
```

This program opens a file and allows the user to move the file pointer. It reads 1 byte and displays the byte value using both the ASCII and two's complement bit models, as well as the file pointer value for that byte. It then prompts the user as to how to move the file pointer. This is repeated until the user enters 0 to quit.