# Dynamic Memory Allocation

In c language, dynamic memory is allocated using the malloc(), calloc() and realloc() functions. The dynamic memory required to be freed using the free() function.

# Malloc function

Definition of the malloc function is as below.

```
void *malloc(size_t size);
```

It allocates a memory block of length "size" bytes and return a pointer to the block. It will return NULL if the system does not have enough memory.

The C standard defines void* is a generic pointer that is required to be casted to the required type. Most C compilers need this casting. However, the latest ANSI C standard does not require.

E.g.

```
int* p = (int *) malloc (sizeof(int));
```

# Calloc function

Definition of calloc function is as below.

```
void *calloc (size_t num, size_t size);
```

It allocates a memory block of length "num * size" bytes and return a pointer to the block. It will return NULL if the system does not have enough memory. One thing more it does that, it initializes every byte to zero.

# Realloc function

Definition of realloc function is as below.

```
void *realloc (void *ptr, size_t newSize);
```