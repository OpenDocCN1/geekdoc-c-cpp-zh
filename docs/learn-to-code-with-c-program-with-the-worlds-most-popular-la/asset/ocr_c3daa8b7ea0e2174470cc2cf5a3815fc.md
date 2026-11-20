We then create the file pointer using the command **fopen** (for ‘file open’). We open the file at `/home/pi/input.txt`, and we set the mode to `"rb"`, which indicates ‘read binary’. This creates the file pointer and initialises it to the beginning of the file.

We then check to see if the file pointer is non-zero; if the pointer is returned as zero, the file wasn’t successfully opened. (For a read, this usually indicates that the file doesn’t exist.)

If the file pointer does exist, we call the function **fgetc** (for ‘file get character’) in a loop; each time this function is called, it reads a single byte from the file, and then advances the file pointer to the next byte in the file. When the file pointer reaches the end of the file, it returns the special value **EOF** (for ‘end of file’). So we print the value returned by **fgetc** each time until it returns **EOF**.

Once we have finished reading the file, we finish access to it by calling **fclose** (for ‘file close’), which frees the file pointer and allows you to reuse it to access another file.

Note that while **fgetc** reads characters, it returns an integer; this is because the code for **EOF** falls outside the valid range of a char variable (0 - 255). Unless at the end of a file, **fgetc** returns an integer value which can always be treated as a char.

# Writing a file

To write to a file, we use a file pointer in exactly the same way, but we open it in a mode for writing.

```
#include <stdio.h>
```

```
void main (void) {
FILE *fp; int value;
```

```
fp = fopen ("/home/pi/output.txt", "wb");
```

```
[ REMEMBER TO FCLOSE ]
```

It's easy to forget to call fclose on