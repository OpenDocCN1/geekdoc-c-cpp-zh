```
DecPack_destroy(dp);
return EXIT_SUCCESS ;
}
```

This is the Makefile

```
# CH18:decimal/Makefile
GCC = gcc
CFLAGS = -g -Wall -Wshadow
VALGRIND = valgrind --tool=memcheck --verbose --log-file
depack: depack.c depack.h main.c
	$(GCC) $(CFLAGS) depack.c main.c -o $@
	$(VALGRIND)=valgrindlog ./depack
clean:
	/bin/rm -f *.o depack *log
```

# 18.3 Binary File and Pointer

Section 17.6 describes how to use fread and fwrite to read and write the attributes of an object. What happens if the object contains one or more pointers? Consider the following example:

```
// CH18:fread/array.c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#pragma pack(1) // tell compiler not to pad any space
typedef struct
{
	int length;
	int * data;
} Array;
// for simplicity, this program does not check errors
int main(int argc, char **argv)
{
	int length = 10;
	char * filename = "data";
	Array * aptr1 = NULL;
	printf("sizeof(aptr1) = %d\n, (int) sizeof(aptr1));
	aptr1 = malloc(sizeof(Array)); // need to allocate Array first
	printf("sizeof(aptr1) = %d, sizeof(Array) = %d\n",
		(int) sizeof(aptr1), (int) sizeof(Array));
	// allocate memory for the data
	aptr1 -> length = length;
```