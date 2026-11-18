
### Hint 146: The C++ std::string class allocates memory. But it also destroys it and is carefully designed to avoid memory leaks. (Next Hint 359. Answer 66.)

### Hint 147: Some compilers, including the one used for this program, let you optimize and debug. (Next Hint 11. Answer 84.)

### Hint 148: The g++ issues the warning:

```
/tmp/ccU6aEe.o: In function `std::string::_M_data() const':
/home/sdo/local/include/g++-v3/i686-pc-linux-gnu/bits/gthr-single.h:(.text+0x0): multiple definition of `value'
/tmp/ccnm8Bd.o:(.data+0x0): first defined here
/usr/lib/gcc-lib/i686-pc-linux-gnu/g++-v3/i686-pc-linux-gnu/collect2: ld returned 1 exit status
```

(Answer 57.)

### Hint 149: The item printed is a pointer. (Next Hint 347. Answer 86.)

### Hint 150: When does the string first_name get initialized? When does full_name? Who enforces that order? (Answer 3.)

### Hint 151: "\n" is newline. (Answer 37.)

### Hint 152: If we do nothing with result, then why bother to compute it? (Answer 89.)

### Hint 153: The declaration

```
struct info *new_info(void)
```

contains a clue. (Next Hint 101. Answer 98.)

### Hint 154: How many pointers are there? How many things are they pointing to? (Next Hint 209. Answer 64.)

### Hint 155: The g++ compiler outputs the warning:

```
equal.cpp: In function `int main()':
equal.cpp:15: warning: suggest parentheses around assignment used as truth value
```

(Next Hint 208. Answer 47.)

### Hint 156: Output is:

```
Customer must pay -10
```

(Next Hint 115. Answer 31.)

### Hint 157: Your results may vary. (Next Hint 79. Answer 111.)

### Hint 158: SAIL and C share almost no syntax. The two languages are entirely different. Yet the same single-character mistake is responsible for both programs going wrong. (Next Hint 220. Answer 53.)

### Hint 159: Normally C++ uses "pass by value" to pass parameters. That means that the value is copied into the subroutine. (Next Hint 233. Answer 40.)

### Hint 160: The output contains a bunch of integers. (Answer 99.)

### Hint 161: I count 3. (Next Hint 293. Answer 71.)

### Hint 162: This looks a lot like Program 58. (Next Hint 178. Answer 36.)

### Hint 163: What does ++i return? What does i++ return? (Next Hint 93. Answer 87.)

### Hint 164: Your results may vary. (Next Hint 19. Answer 85.)

### Hint 165: Everyone knows that (x*4)/4 = x. That is basic mathematics. (Next Hint 80. Answer 1.)

### Hint 166: If you think the compile time switches have to do with optimization, you're wrong. (Next Hint 358. Answer 63.)

### Hint 167: What numbers can be represented by a 3-bit signed number? (Next Hint 169. Answer 42.)

### Hint 168: The output is:

Division 5

(Next Hint 202. Answer 91.)

### Hint 169: What numbers can be represented by a 2-bit signed number? (Next Hint 52. Answer 42.)

### Hint 170: What's printed is:

pi is 1413754136

Results are machine-dependent. (Next Hint 203. Answer 10.)

### Hint 171: All bit arrays are not the same size. (Next Hint 353. Answer 56.)

### Hint 172: What you see is what you get. (Next Hint 46. Answer 69.)

### Hint 173: So where does the uncaught exception come from? (Next Hint 61. Answer 55.)

### Hint 174: gcc produced the warnings:

```
strcat.c: In function 'full_name':
strcat.c:19: warning: implicit declaration of function 'strcpy'
strcat.c:20: warning: implicit declaration of function 'strcat'
strcat.c:20: warning: passing arg 2 of 'strcat' makes pointer from integer without a cast
strcat.c: In function 'main':
strcat.c:28: warning: implicit declaration of function 'printf'
```

(Answer 41.)

### Hint 175: The statement is absolutely useless if the program is run normally. (Next Hint 232. Answer 80.)

### Hint 176: Your results may vary. (Next Hint 24. Answer 18.)

### Hint 177: Results are system- and compiler-dependent. (Next Hint 49. Answer 26.)

### Hint 178: This is a C++ version of the error in Program 58. (Answer 36.)

### Hint 179: The ABORT statement looks like a statement. It's not. (Answer 105.)

### Hint 180: The output is:

-XXXXXXXXXXXXXX

(Next Hint 303. Answer 19.)

### Hint 181: Where does scanf leave the file when it stops reading? (Answer 28.)

### Hint 182: The program dumps core when doing the sscanf. (Next Hint 254. Answer 95.)

### Hint 183: Is buffered I/O useful in this case? (Next Hint 213. Answer 65.)

### Hint 184: The problem involves the overuse of delete. (Next Hint 188. Answer 115.)

### Hint 185: We don't always close the file after opening it. The result is that we run out of file descriptors. We need to add some close(fd) statements. (That's 2 of the 3 problems.) (Answer 60.)

### Hint 186: The program uses inline with functions that someone points to. Can that be part of the problem? (Next Hint 219. Answer 77.)

### Hint 187: There's what looks like a useless semicolon at the end of:

result=result/*divisor; /* Do divide */;

It's not useless. (Next Hint 245. Answer 91.)

### Hint 188: The operator delete is used in the copy constructor. What's being deleted? (Answer 115.)

### Hint 189: How many instances of the an_array variable are there? (Next Hint 329. Answer 59.)

### Hint 190: Run it through the preprocessor. (Next Hint 5. Answer 113.)

### Hint 191: What is being returned? (Next Hint 23. Answer 30.)

### Hint 192: The output is system-dependent. (Next Hint 90. Answer 88.)

### Hint 193: The indentation is not correct. (Next Hint 122. Answer 34.)

### Hint 194: The results are system-dependent. (Next Hint 324. Answer 112.)

### Hint 195: prev_ch is created a lot. (Answer 106.)

### Hint 196: What's modified by volatile? (Answer 61.)

### Hint 197: The setbuf causes the data to be put where? (Next Hint 88. Answer 83.)

### Hint 198: M_PI is defined in math.h as

```
#define M_PI 3.14159265358979323846 /* pi */
```

(Next Hint 16. Answer 10.)

### Hint 199: What does the function:

```
trouble operator = (const trouble &i_trouble)
```

return? (Next Hint 333. Answer 109.)

### Hint 200: It does not print what's expected. (Next Hint 192. Answer 88.)

### Hint 201: Output:

```
The area is 367
```

(Next Hint 259. Answer 29.)

### Hint 202: So why does the division not happen? (Next Hint 187. Answer 91.)

### Hint 203: The g++ compiler reports the warnings:

```
pi.c: In function 'main':
pi.c:12: warning: int format, double arg (arg 2)
```

(Answer 10.)

### Hint 204: The output is:

```
Y=8
```

(Next Hint 54. Answer 49.)

### Hint 205: MAX is not 10. (Answer 112.)

### Hint 206: The printing is correct as far as C++ is concerned. (Next Hint 99. Answer 15.)

### Hint 207: The g++ compiler issues the warning:

```
bit.cpp: In function 'int main()':
bit.cpp:33: warning: comparison is always 0 due to width of bitfield
```

(Answer 42.)

### Hint 208: Typical runs:

```
$ equal
Enter current balance: 10
You owe 0
$ equal
Enter current balance: 0
You owe 0
$ equal
Enter current balance: -10
You owe 0
```

(Next Hint 267. Answer 47.)

### Hint 209: There is only one name variable and two pointers. (Answer 64.)

### Hint 210: In what order are the constant members initialized? (Next Hint 100. Answer 93.)

### Hint 211: The results are system-dependent. (Next Hint 123. Answer 86.)

### Hint 212: Results are system-dependent. (Next Hint 225. Answer 110.)

### Hint 213: Is buffered I/O used in this case? (Next Hint 127. Answer 65.)

### Hint 214: Obviously, it prints Hello once and two new lines. But it is equally obvious it wouldn't be in this book if it did the sane thing. (Next Hint 64. Answer 50.)

### Hint 215: It looks like there is a comment on line 10 and a comment on line 11. That's not quite right. There's a comment on lines 10 and 11. (Next Hint 138. Answer 62.)

### Hint 216: The fastest method uses no comparison and one subtraction. (Answer 48.)

### Hint 217: The program outputs:

```
Error: Could not open
cout
enable
```

(Next Hint 243. Answer 37.)

### Hint 218: "Bitwise And" is not "Logical And". (Answer 17.)

### Hint 219: The program uses inline with functions that someone points to. Can that be part of the problem? No. That has nothing to do with it. C++ handles this situation just fine. (Next Hint 271. Answer 77.)

### Hint 220: If this were a cipher a frequency analysis of the numbers might provide a clue. Actually this is not a cipher, but a frequency analysis of the digits can prove interesting. (Next Hint 341. Answer 53.)

### Hint 221: remove is two things. (Next Hint 13. Answer 35.)

### Hint 222: Race condition. (Next Hint 132. Answer 92.)

### Hint 223: Most UNIX compilers use 32 bits for an integer. On MS-DOS (and I mean MS-DOS, not Microsoft Windows), integers are usually 16 bits. (Next Hint 258. Answer 104.)

### Hint 224: Typical run:

```
% calc
Enter operator and value:+ 5
Total: 5
Enter operator and value:+ 10
Bad operator entered
Total: 5
Enter operator and value:Bad operator entered
Total: 5
Enter operator and value :q
```
