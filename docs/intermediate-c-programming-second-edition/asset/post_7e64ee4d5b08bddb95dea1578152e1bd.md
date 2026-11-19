

```c
// argv[2]: name of output file (sort by name)
// argv[3]: name of output file (sort by age)
if (argc < 4) { return EXIT_FAILURE; }
PersonDatabase * perdb = Person_read(argv[1]);
if (perdb == NULL) { return EXIT_FAILURE; }
// Person_print(perdb); // uncomment during debugging
Person_sortByName(perdb);
// Person_print(perdb); // uncomment during debugging
if (Person_write(argv[2], perdb) == 0)
{
    Person_destruct(perdb);
    return EXIT_FAILURE;
}
Person_sortByAge(perdb);
// Person_print(perdb); // uncomment during debugging
if (Person_write(argv[3], perdb) == 0)
{
    Person_destruct(perdb);
    return EXIT_FAILURE;
}
Person_destruct(perdb);
return EXIT_SUCCESS;
}
```

The example introduces a new way to debug a program. The intended output should be saved to a file. The sorted Person database can be printed to the computer screen by using a pre-defined FILE pointer called `stdout`. It means “standard output”. You cannot `fopen` this pre-defined pointer. It already exists when any program runs. Information written to `stdout` will appear on the computer screen. The functions `Person.print` and `Person.write` both call `Person.writeHelp`, it writes the database to `stdout` or a file.

This is an example of the DRY (Don't Repeat Yourself) principle. Here we reuse the same code for saving the data to a file and for printing the same data to the computer screen. If the format of the data needs changes, then only one place needs to be changed. This saves time and reduces the chance of mistakes.

The program calls `qsort`, passing the array of `Person *` pointers—each element of the array is a pointer to a `Person` object. Therefore, each item’s size is `sizeof(Person *)`. The two comparison functions, `compareByName` and `compareByAge`, need some careful thought. Consider this statement:

```
const Person * * pp1 = (const Person * *) p1;
```

Each argument (p1 and p2) is the address of an array element. Each element is a pointer to a `Person` object, i.e., `Person *`. Thus, the arguments to the comparison functions are pointers to `Person`, i.e., `Person * *`. One of those `*` simply means it is a pointer. The rest, `Person *`, is what is being pointed to. The two arguments `pp1` and `pp2` in the comparison functions are `Person * *`.

Next, consider

```
const Person * pv1 = * pp1;
```

Inside each function, pv1 and pv2 are the pointers to Person objects, i.e., Person *. Table 4.4 summarizes the different ways of using *. In this comparison function, the first * (after Person) means that pv1 is a pointer. The second * (after ==) means dereferencing pp1. Dereferencing a pointer means going to the address stored in pp1, and retrieving the value stored at that address. Since pp1 is the address of another pointer (pp1 is the address of an address), pp1's value is also an address; * pp1 is a pointer and this address is assigned to pv1. For pv1, the names and ages are obtained by using pv1 -> name and pv1 -> age. The comparison function compareByName compares pv1 -> name with pv2 -> name. The second comparison function compares pv1 -> age with pv2 -> age.

Testing the program needs to compare the answers of the program against the correct answers. We can use the Linux program sort to generate the correct answers. The correct answers are generated as follows: (1) sort -n: the first column and treat the column as numbers. Without -n, the first column will be treated as strings and "10" is before "9" because 1 is before 9. (2) sort -k 2: sort by the second column.

This is the Makefile for building and testing the program.

```
# CH18:sort/Makefile
CFLAGS = -g -Wall -Wshadow
GC = gcc $(CFLAGS)
SRCS = person.c main.c
OBJS = $(SRCS:%.c=%.o)
TEST = ./main database output1 output2
VALGRIND = valgrind --tool=memcheck --leak-check=full
VALGRIND += --verbose --log-file=logfile

main: $(OBJS)
	$(GC) $(OBJS) -o main

test: main
	$(TEST)
	diff output1 sortbyname
	diff output2 sortbyage
	$(VALGRIND) $(TEST)

memory: main
	valgrind --leak-check=yes --verbose $(TEST)

.c.o:
	$(GC) $(CFLAGS) -c $*.c

clean:
	rm -f *.o *~ a.out main output* logfile
```

### 18.2 Packing Decimal Digits

This problem aims to store two decimal digits per byte. The minimum unit of information in a computer is called a bit. One bit can have two possible values: 0 or 1. A sequence of bits can be used to represent a binary number, a number in base 2. This is a binary system. We usually think of numbers in base ten, the decimal system. In base ten we form numbers with ten different values: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. What does 2783 mean in the decimal system? Two thousands + seven hundreds + eight tens + three:

2 \times 10^3 + 7 \times 10^2 + 8 \times 10 + 3 \times 10^0

How does this relate to the binary systems? The number binary 10110 means:

1 \times 2^4 + 1 \times 2^2 + 1 \times 2^1 + 0 \times 2^0

Another commonly used number system is the hexadecimal system. Hexadecimal numbers are in base sixteen, and thus require sixteen symbols: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F. What does EA29 mean in the hexadecimal system? It means

E \times 16^3 + A \times 16^2 + 2 \times 16^1 + 9 \times 16^0

In C programs, hexadecimal numbers start with 0x (or 0X), for example, 0xAC, 0x9B, and 0x15. Sixteen is the fourth power of two and one hexadecimal digit can express a 4-bit binary number. A decimal number requires four bits. Table 18.1 shows the relationship between the three different number systems: In general, if a number system is base n, n symbols are allowed: zero, one, two, ..., n - 1. A number a_m a_{m-1} ... a_0 means

a_m \times n^m + a_{m-1} \times n^{m-1} + a_{m-2} \times n^{m-2} + ... + a_1 \times n^1 + a_0 \times n^0

How can we convert a number to a different system? If a decimal number is 273, what is the binary representation? 273 = 256 + 16 + 1 = 2^8 + 2^4 + 1 + 1 = 1 0000 0000_b + 1 0000_b + 1. Therefore, 273_d = 1 0001 0001_b. Here, the subscripts _d_ and _b_ indicate the numbers are decimal and binary respectively. Space is added between the four binary digits in order to make the numbers easier to read.

TABLE 18.1: Different number systems. D: Decimal, B: Binary, H: Hexadecimal.

| D | B | H | D | B | H | D | B | H |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 8 | 1000 | 8 | 16 | 10000 | 10 |
| 1 | 0 | 1 | 9 | 1001 | 9 | 17 | 10001 | 11 |
| 2 | 10 | 2 | 10 | 1010 | A | 18 | 10010 | 12 |
| 3 | 11 | 3 | 11 | 1011 | B | 19 | 10011 | 13 |
| 4 | 100 | 4 | 12 | 1100 | C | 20 | 10100 | 14 |
| 5 | 101 | 5 | 13 | 1101 | D | 21 | 10101 | 15 |
| 6 | 110 | 6 | 14 | 1110 | E | 22 | 10110 | 16 |
| 7 | 111 | 7 | 15 | 1111 | F | 23 | 10111 | 17 |

In C programs, the minimum size of a variable is one byte (8 bits) and its type is unsigned char. The valid decimal values for unsigned char are 0 through 255, inclusive. It is not possible to have a one-bit variable in C programs. Also, C does not allow for the expression of binary numbers. For example, 1010 0110_b is expressed as 0xA6; 1100 1011_b is expressed as 0xCB. If gcc is used, binary numbers may be expressed by adding prefix 0b. For example, 0b1010 is the number 10_d. This is gcc's extension, and may not work in other compilers. Instead, binary numbers should be expressed as hexadecimal numbers. ASCII (American Standard Code for Information Interchange) uses 8 bits (i.e., one byte) to store characters. This is inefficient if only decimal numbers (0, 1, 2, ..., 9) are needed. Only 4 bits are necessary for storing a single decimal digit.

This problem asks you to implement a structure called DecPack: it packs two decimal digits into one single byte (unsigned char). Each DecPack object has three attributes:

- size: the maximum number of decimal digits that can be stored in a DecPack object.
- used: the actual number of decimal digits that are stored in a DecPack object.
- data: an array of unsigned char. Each element stores one or two decimal digits. The upper (i.e., left) 4 bits stores one decimal digit and the lower (i.e., right) 4 bits stores another decimal digit. If size is an even number, the array has size / 2 elements. If size is an odd number, the array has (size + 1) / 2 elements.

When inserting a decimal digit using DecPack_insert, the function checks whether data is full. If it is full, then the size of the data array doubles. The old array is copied to the new array and the memory for the old array is released. If a byte has not been used, then the decimal digit uses the upper 4 bits. If the upper 4 bits of a byte are already used, the decimal digit uses the lower 4 bits. When deleting a decimal digit using DecPack_delete, the function modifies used and returns the most recently inserted decimal digit. The digit's value must be between 0 and 9 (not '0' to '9'). Please be aware that '0' corresponds to value 48 in the ASCII table. For simplicity, DecPack_delete does not shrink the data array even if used is zero. The DecPack_print function prints the decimal digits stored in the object. The printed decimal digits should be between '0' and '9'—if the decimal digit is 0, then '0' is printed, if the decimal digit is 1, then '1' is printed. Finally, DecPack_destroy releases the memory.

C provides several ways to directly manipulate the bits in a byte. Table 18.2 shows several operators for bit values. The bit-wise AND operation is used between two numbers. If the bits from both numbers are 1, the resulting bit is 1. If one or both bits are zero, then the resultant bit is zero. Sometimes, a program wants to keep some bits while discarding the other bits. For example, if the program wants to keep only the lower (right) four bits of a byte, then the program uses bit-wise AND with 0x0F (0000 1111b). Table 18.3 (b) shows this example.

TABLE 18.2: Operators for bits.

| operation | operator |
|---|---|
| bit-wise AND | & |
| bit-wise OR | \| |
| shift left | << |
| shift right | >> |
| exclusive or (XOR) | ^ |

TABLE 18.3: (a) The output of AND is 1 only if both bits are 1. (b) AND to block or pass bits.

(a)

| & | 0 | 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

(b)

| & | - | - | - | - | a | b | c | d |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
|   | 0 | 0 | 0 | 0 | a | b | c | d |

It does not matter whether a is 0 or 1, the first (highest) four bits, the result will always be 0. The other four bits: a, b, c, and d are either 0 or 1 depending on the values of a, b, c, and d. The value 0xF0 is called a mask. A mask blocks some bits and allows other bits to pass through. If a program wants to check if the leftmost bit is 1 or 0, then it can use a mask whose binary representation is 1000 0000b (0x80 in hexadecimal). The following example checks whether the variable a's leftmost bit is 1 or 0:

```
unsigned char a = 161;
unsigned char mask = 0x80; // binary 1000 0000
if ((a & mask) != 0) // must not use == 1
{
    // a's leftmost bit is 1
}
else
```

