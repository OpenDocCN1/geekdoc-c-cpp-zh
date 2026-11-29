The first expression is quite clear, considering that the assignment operation performed on myvar was myvar=25. The second one uses the address-of operator (&), which returns the address of myvar, which we assumed it to have a value of 1776. The third one is somewhat obvious, since the second expression was true and the assignment operation performed on foo was foo=&myvar. The fourth expression uses the *dereference operator* (*) that can be read as “value pointed to by”, and the value pointed to by foo is indeed 25.

So, after all that, you may also infer that for as long as the address pointed to by foo remains unchanged, the following expression will also be true:

```
*foo == myvar
```

# Size of pointers

The size of a pointer is dependent upon the architecture of the computer a 32-bit computer uses 32-bit memory addresses consequently, a pointer on a 16-bit machine is 16 bits (2 bytes), on a 32 bit machine, a pointer would be 32 bits i.e. 4 bytes, On a 64-bit machine, a pointer would be 64 bits (8 bytes).

```
#include<iostrearm.h>

#include<conio.h>

int *iptr;
char *cptr;
float *fptr;
void main()
{
clrscr();
cout<<"size of integer pointer is :"<<sizeof(iptr)<<endl;
cout<<"size of character pointer is :"<<sizeof(cptr)<<endl;
cout<<"size of float pointer is :"<<sizeof(fptr);
}
```

# output

```
size of integer pointer is : 4
size of character pointer is : 4
```