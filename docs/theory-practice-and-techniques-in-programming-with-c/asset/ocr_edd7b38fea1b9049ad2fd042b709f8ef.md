void *realloc( void *block, size_t size);

realloc() returns the address of the reallocated block, which may be different that the address of the original block. If the block cannot be reallocated, or size== 0, realloc() returns NULL. free() deallocates a memory block allocated by a previous call to calloc(), malloc(), or realloc().

```
#include
```

```
void *free( void *block );
```

free() does not return any value. Pointers can also be used to address dynamically allocated blocks of memory that can be used as arrays. Dynamic allocation of a block of memory takes place during execution. The size of the dynamic block is specified using arguments to standard library functions such as malloc(), calloc(), and realloc(). This is in contrast to the dimension of an array, which is fixed by a constant or by a constant expression in a declaration. The following is a sample program written in C that uses a dynamically allocated array:

```
/***** * Program Name : sum_num.c * Description : Allocate a dynamic array of a * : stated size; load numbers into * : the array and then sum the * : numbers in the array **/*****
```

```
#include 
#include 
#include 
int main()
{
int retval; /* value returned from scanf */
```