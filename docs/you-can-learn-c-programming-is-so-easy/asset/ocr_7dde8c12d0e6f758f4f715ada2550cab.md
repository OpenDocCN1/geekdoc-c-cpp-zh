language and its library, dynamic memory can also be used through the functions malloc, calloc, realloc and free,

which are also available in C++ including the <cstdlib> header file (see cstdlib for more info).

The memory blocks allocated by these functions are not necessarily compatible with those returned by new, so

each one should be manipulated with its own set of functions or operators.