2. Size of structure is size of all data members.

# Union:

+   1. Each data members begin at same location.

+   2. Size of union is longest data member size.

Both structure and union are completely different.

# Q. 49. What is the difference between “w” and “w+” modes in C?

# Answer

“w” mode opens file for write only purpose, such as O_CREAT|O_TRUNC|O_WRONLY mode, but “w+” opens the file both in read and write purpose, such as O_CREAT|O_TRUNC|O_RDWR modes.

# Q. 50. What is the difference between typedef and #define ?

# Answer

typedef obeys the scope rules of the compiler but #define does not obey the scope rules.