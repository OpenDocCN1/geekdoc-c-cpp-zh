![](bbox=[0.33, 0.095, 0.87, 0.34])

# Figure 5.1 The steps in creating, using, and closing a stream.

In this example, bytes are being sent down a stream using the fprintf() function. For the rest of the examples in this section, we will assume that this code has been successfully executed, so that the file data.txt exists and is available for access. For example, consider the following code:

```
#include <stdio.h>
main()
{
FILE *fpt;
char text[80];
fpt=fopen("data.txt","r");
fscanf(fpt,"%s",text);
printf("%s\n",text);
fclose(fpt);
}
```

In this example, bytes are being transported on a stream using the fscanf() function. Assuming this code is stored in a file called demo-fscanf.c, then compiling and executing it would produce the following output:

```
ahover@video> gcc -o demo-fscanf demo-fscanf.c
ahover@video> demo-fscanf
Forty-two
ahover@video>
```

The generic functions for transporting bytes on streams are fread() and fwrite(). The fread() function reads bytes from a source into the program. For example: