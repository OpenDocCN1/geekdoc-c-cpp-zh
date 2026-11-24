# 72. Memory allocation fails (If working in DOS environment i.e. using Borland Turbo C 3.0 or Borland Turbo C 4.5) Memory allocation successful (If working in Windows environment i.e. using MS VC++ 6.0)

Explanation: The maximum size of the memory block that can be allocated using the malloc function depends upon the environment in which you are working. The maximum size of memory block that can be allocated with the help of the malloc function in DOS environment is 65535 bytes i.e. 64 KB. If the memory block of size greater than 65535 bytes, is to be allocated, the function farmalloc can be used.

Some of the latest compilers do not support the farmalloc function.

# 73. Hello HelloReaders!!

Caution: The code may sometimes give memory exception.

Explanation: The function malloc is used to allocate a memory block of 6 bytes. The function strcpy is used to place the string "Hello" in the allocated memory block. The allocated memory block is big enough to successfully accommodate the five characters of the string "Hello" and a terminating null character. The function strcat concatenates the string "Readers!" with the string "Hello". Now, the memory block cannot fully accommodate the string "HelloReaders!". Hence, some of the characters are written into the unallocated memory space. This access to the unallocated memory space may sometimes lead to an exception or abrupt program termination. However, it is highly probable that the user will get the correct result.

# 74. Hello HelloReaders!!

Explanation: The function malloc is used to allocate a memory block of 6 bytes. The function strcpy is used to place the string "Hello" in the allocated memory block. The allocated memory block is big enough to successfully accommodate the five characters of the string "Hello" and a terminating null character, but it is not big enough to accommodate the string "HelloReaders!". If the string "HelloReaders!" is placed in the memory block of present size, some of the characters of the string will be written into the unallocated memory space. This may lead to an abnormal behavior. Hence, the realloc function is used to resize the memory block and to make it big enough so that it can hold the string "HelloReaders!". After resizing the memory block, the string "Readers!" is concatenated with the string "Hello" already present in the reallocated memory block. Since the entire string is accommodated into the reallocated memory block, there will be no abnormal behavior.

# 75. The value of variable var is 200

Explanation: The typedef storage class specifier is used for creating a synonym name i for the type int. After this statement, the synonym name i can be used in the place of the type int. Hence, the initialization statement i var=200; is equivalent to int var=200.

# 76. Compilation error "Two many storage classes in declaration in function main"

Explanation: Only one storage class specifier can be used in a declaration statement. In the declaration statement typedef static i; two storage class specifiers, namely typedef and static are specified. This leads to a compilation error.