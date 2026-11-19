
```
ret = fread(curbyte, sizeof(unsigned char), 1, fptr);
}

if (ret != 1) { return -1; } // read fail
// shift the bit to the correct location
unsigned char temp = (*curbyte) >> (7 - (*whichbit));
temp = temp & 0x01; // get only 1 bit, ignore the others
*whichbit = ((*whichbit) + 1) % 8; // increase by 1 for the next bit
*bit = temp;
return 1;
}
int readByte(FILE *fptr, unsigned char *onebyte,
             unsigned char *whichbit, unsigned char *curbyte)
{
    int iter;
    unsigned char byte = 0;
    unsigned char bit;
    for (iter = 0; iter < 8; iter++)
    {
        if (readBit(fptr, &bit, whichbit, curbyte) == -1) { return -1; }
        byte <<= 1;
        byte = byte | bit;
    }
    *onebyte = byte;
    return 1;
}
```

## 27.4.5.4 removePad Function

This function removes the remaining bits in a byte.

```
int removePad(FILE *fptr, unsigned char *whichbit,
              unsigned char *curbyte)
{
    int rtv;
    unsigned char bit;
    while ((*whichbit) != 0)
    {
        rtv = readBit(fptr, &bit, whichbit, curbyte);
        if (rtv == -1) { return -1; }
    }
    return rtv;
}
```

## 27.4.5.5 decodeFile Function

The function reads the bits from the compressed file. If the bit is 0, it goes to the left child. If the bit is 1, it goes to the right child. If a leaf node is encountered (line 51), the letter is printed to the output file.

```
static void decodeFile(FILE *infptr, char *outfile,
   int length, TreeNode *tree)
{
   FILE *outfptr = fopen(outfile, "w");
   if (outfptr == NULL) { return; }
   unsigned char bit;
   unsigned char whichbit = 0;
   unsigned char curbyte = 0;
   TreeNode *tn = tree;
   while (length > 0) {
      readBit(infptr, &bit, &whichbit, &curbyte);
      if (bit == 0) { tn = tn->left; }
      if (bit == 1) { tn = tn->right; }
      if ((tn->left) == NULL) // leaf node
      {
         fprintf(outfptr, "%c", tn->ascii);
         tn = tree; // return to the top
         length--;
      }
   }
   fclose(outfptr);
}
```

## 27.4.6 Compression Ratios

What compression ratio can be achieved by this method? Let's consider the LaTeX source for Chapter 13 (this book uses LaTeX; it is a text formatting program). The original LaTeX file had 47,964 bytes. The compressed file has 29,573 bytes. The compression ratio is 1.62 (29573 / 47964 = 1.62). The Nobel Lecture by Dr. Marie Curie in 1911 has 26,476 bytes. The compressed file has 14,660 bytes. The compression ratio is 1.80. The most frequently used letter is space and it occurs 3,938 times. The least used letters include *, X, U, and J. Each appears only once. The shortest code has 3 bits; the longest code has 15 bits.

## 27.5 Problems

### 27.5.1 Compression Tree

A file has 20 a followed by 20 b. Write down the post-order description of the compression tree in the text format.

### 27.5.2 Compressed File

Continue the previous problem. Write down the entire compressed file (including the tree, the length, the codes) in the text format.

### 27.5.3 Compressed File

Continue the previous problem. What is the output of xxd -b when the input is the binary format of the compressed file?

### 27.5.4 One-Letter Input

If the input file has only one letter $ and it repeats 100 times. What is compressed file in the text format?

### 27.5.5 Compressed File

Continue the previous problem. What is the output of xxd -b when the input is the binary format of the compressed file?

### 27.5.6 Number of Leaf Nodes

Is it possible that the tree has an odd number of leaf nodes?

### 27.5.7 Compression Ratio

If an input file has 100 letter $ (i.e., $ repeats 100 times), what is the compression ratio using the binary format?

If an input file has 10,000 letter X followed by 10,000 letter Y, what is the compression ratio using the binary format?

### 27.5.8 Tree Description

If the compression tree is

```
a1a$1X0a1Y2Y1a00100000
```

What is the code for X? What is the code for Y?

### 27.5.9 Highest Possible Compression Ratio

Using the compression method described in this chapter, what is the highest possible compression ratio?

### 27.5.10 Lowest Possible Compression Ratio

Using the compression method described in this chapter, what is the lowest possible compression ratio?

## Index

- ->, 201-203, 205-207, 210, 212-213, 235-236, 239, 241-244, 254, 257, 258, 260-264
- <<, 228-229
- >>, 228-229
- ^, 228, 230
- *, 35-38, 40, 44, 68, 200-210, 212-214, 217-219
- -lgtest, 290
- -pthread, 290
- ./, 5
- exec, 4
- #define, 102, 196
- $, 3
- &, 16, 35, 36, 38-40, 43, 44, 201, 228
- \0, 69-74, 107
- \n, 104, 107
- A
- a.out, 4
- Abstract data type, 292, 308
- accept, 341
- ACM, see Association for Computing Machinery
- Address, 8, 23, 35-38
    - retrieving, 16-17
- Address offset, 42
- Address-value pairs, 8, 18
- AF_INET, 336
- Algorithm, 94, 177, 350, 356
    - exponential-time, 271
    - polynomial-time, 271
- Allocate memory, 77
- Amdahl's law, 285-288
    - limits of, 288
    - speedup vs. efficiency, 286-287
    - understanding, 287
- American Standard Code for Information Interchange (ASCII), 72, 102, 104, 113, 227, 356, 358
- areDistinct function, 56-57
- argc, 4-6, 55-56, 74-75, 80, 84-87, 89, 93, 96, 98, 100, 101
- Argument, 5, 12, 85, 199
- argv, 3, 5, 55, 73, 74, 76, 101
- Arithmetic operations, 297-300
- Array, 15-16, 41-44, 69, 77, 82
    - allocate memory, 77
    - of characters, 69-71
    - index, 16, 28, 117-119
- Array, sorting, 88
- gcc -fsanitize, 93
    - generating test input and expected output, 88
- Makefile, 91-92
- sort integers, 98-101
- valgrind, 92-93
- ASCII, see American Standard Code for Information Interchange
- Association for Computing Machinery (ACM), xxxi, 395
- Atomic operation, 282
- Atom, 282
- B
- Backtrack, 324
- Balls selection with restrictions, 140, 150-151
    - balls of three colors, 140
    - balls of two colors, 139-140
- Big endian, 337, 364
- Binary file, 213-216
    - and pointer, 234-236
- Binary search, 175-177
- Binary search trees, 255, 256-257
    - counting the different shapes of, 264-266
    - deleting from, 262-264
    - destroying, 264
    - inserting data into, 257-259
    - printing, 260-262
    - searching, 259-260
- Binary tree, 254, 255-256, 257, 260-262, 264-266
- Bit, 8, 226, 362-365
- Bitmap (BMP), 342
- Block diagram, 26
- Bottom-up, 158, 160
- Bubble Sort, 99-100
- Buffer overflow attack, 107
- Bugs, xxiv, 24
    - developing software and coding, 26
    - after coding, 28
    - before coding, 26
    - during coding, 27
    - how to comment code, 30-31
    - post-execution and interactive debugging, 28-29
    - production code, separate testing code from, 29
    - software development, rules in, 24-25
    - using assert correctly, 30
- buildCodeBook function, 372-374
- buildCodeBookHelper function, 373
- buildCodeTree function, 371
- Byte, 8, 228
- C
- C++, 121, 122
- Calculus, 271
- Call-by-value, 35
- Callee, 35
- Call stack, 11, 17, 170
    - addresses, retrieving, 16-17
    - arrays, 15-16
    - drawing, 22, 23
    - examination with ddd, 19-22
    - function arguments, 12-13
    - local variables, 14
    - return location, 10-12
    - value address, 14-15
- Catalan numbers, 188, 265, 266
- cd cprogram, 3
- C function
    - fclose, 55, 103, 105-109, 346
    - feof, 102
    - fgetc, 102-104, 106, 213
    - fgets, 31, 107-108, 114, 213
    - fopen, 54, 101-103, 105-109, 213, 225, 346
    - fprintf, 104, 213
    - fread, 213, 234-236, 345, 346
    - free, 79-87, 112, 242, 346
    - fscanf, 55, 103-107, 213
    - fseek, 55, 110, 237
    - fwrite, 213, 234-236, 346
    - gettimeofday, 159
    - islower, 112
    - isupper, 112
    - main, 4, 54
    - malloc, 55, 77-87, 112, 203-204, 252, 345
    - printf, 4
    - pthread_create, 269
    - pthread_join, 270
    - qsort, 94-100, 110, 225, 269
    - scanf, 89, 106
    - sizeof, 78-80, 87, 216, 234
    - strchr, 73
    - strcmp, 72, 98
    - strcpy, 71
    - strlen, 70
    - strstr, 73, 114-115
- Change directory (cd), 3
- Characters, counting the occurrences of, 112-114
- C header
    - ctype.h, 112
    - stdint.h, 343
    - stdio.h, 4
    - stdlib.h, 4
- Class, 291
- C library
    - -lpthread, 270
- Client, 336
- cling, 293
- Closed form, 143, 144
- Cloud computing, 3
- Code tree, building, 359-361
- Coding, 26
    - after, 28
    - before, 26
    - during, 27
- Coding tree, 361-362
- Color equalization, 352-353
- Color filter, 348-349
- Color histogram, 355
- Colors, inverting, 349-350
- Combination, 184
- Command-line arguments, 74
- Comma separated value (CSV), 336
- Comment, 30-31
- Communication domain, 336
- compareint function, 97
