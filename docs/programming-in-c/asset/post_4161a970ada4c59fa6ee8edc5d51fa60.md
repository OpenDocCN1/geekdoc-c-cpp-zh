
The problem of finding the sum of the first 100 natural numbers can be implemented as illustrated in the following:

```
number = 1;
sum = 0;
while (number <=100)
{
    sum = sum + number;
    number = number + 1;
}
```

This is an example of while loop in C language. Whatever is given within the braces will get executed repeatedly till the condition is satisfied, i.e., count <= 100.

## WRITING THE PROGRAM

### Modular Design

A good program is one which will contain a main program, and which calls sub-programs to carry out specific tasks. The sub-programs do what the main program asks them to do. Each language gives different names to sub-programs. Sub-programs are known as functions in C. The more number of functions, the faster will be the development of the entire program. Quality of a program also gets enhanced if the program is made modular as mentioned above with functions. Each function receives input and may return some output to the called program. By dividing the program into a number of functions, the problem can be divided and conquered. This facilitates focus on small problems and dealing with one problem at a time.

### Choice of Variable Names

There are rules for naming variables used in a program. Most of the programming languages allow even a single character for the name of a variable. Most languages allow up to eight characters for variable names. Programmers generally dislike typing long names and end up with single character variable names. Such single character variables reduce the readability of a program. Therefore, meaningful names should be formed. For example, variable 'Mark' can be called 'mark' itself, whereas employee can be named as 'employee' or 'emp'; to indicate account the variable name 'acc' can be formed, but not simple 'a'; the name for quantity may be 'qty' rather than 'q'; the variable name for average may be 'avg' but not an 'a'. In short, the variable name should be indicative of the contents of the variable. Therefore, a variable name should be formed in such a manner as to indicate the item it represents.

### Documentation of Programs

It would be very difficult for one to understand one's own program if it is made up of one large program without modularization, with short variable names and without adequate comment statements. Therefore, it would be next to impossible to understand somebody else's program without its adequate documentation. Most programming languages provide for comment statements, which should be used liberally to document what the program is about. Some programmers introduce too many comment statements to get more money from the buyer. But, that is unethical. The role of comment statements is to make the programs / functions sufficiently understandable. At the end of developing the program, it would be better to get from the developer a listing of the program along with a short write-up on what the program does, preferably at each module.

## TESTING THE PROGRAM

A program developed is not complete unless it is tested thoroughly and found to function properly. Therefore, programs are to be tested with test data. In the case of a palindrome program, one can supply it in both forms—palindrome as well as non-palindrome and check whether the program identifies both correctly. In this example, there are only two possible conclusions. However, in complex problems there will be many conclusions, and the test data should be such that all possibilities are checked. Sample inputs should be supplied to the program to check whether the output meets the requirements.

Before proceeding to test the program, it would be better to determine the valid inputs, which would give valid outputs. It would also be a good idea to test the program with invalid inputs, i.e., inputs which may lead to error conditions. Invalid inputs are those, which are beyond the range of input, or data types different from those specified, etc. In such cases, it would be of interest to know whether the program gives an error message and continues without terminating abruptly. This is called gracious degradation. This concept may be difficult for beginners to comprehend but they could try to look for inputs, which will lead to error conditions. The test results are to be documented so that at a later point of time, the same test cases could be executed for demonstrating the correct performance of the program.

## SAMPLE ALGORITHMS

Let us look at some algorithms, which are often required for problem solving using computers.

### Exchanging Values of Two Variables

We come across a need to swap values contained in two variables in many applications such as sorting. If we simply interchange the values, one of the values will be lost. For instance, if we want to swap values contained in var1 and var2 and if we do as given below, what happens?

```
var1 = var2
var2 = var1
```

In the above, no doubt the contents of var2 will be transferred to var1. But, when we come to the second statement, var2 will get the current value of var1, which is nothing but the original value of var2. Thus, the value contained originally in var1 will be lost. To avoid this, we need to declare another variable of the same type, say temp. Now, we can achieve swapping in three steps as given below:

```
temp = var1
var1 = var2
var2 = temp
```

Here, the original value of var1 is stored in temp. Now, var2 is transferred to var1. Thus, var1 contains the original value of var2. Then the contents of temp, which is nothing but the original value in var1, is transferred to var2. Thus, swapping of values contained in two variables needs three steps and declaring another variable of the same type. The complete algorithm to swap two integers is given below:

### 1. Algorithm to exchange (swap) values

This algorithm is for swapping two numbers.

Swap (int var1, int var2)

- 1. Read var1 and var2
- 2. Declare temp as integer and assign a value of zero to it
- 3. temp = var1
- 4. var1 = var2
- 5. var2 = temp
- 6. Write var1 and var2
- 7. End

Note that the above algorithm receives two inputs (read) and two outputs (write). The algorithm terminates after writing the values, which is indicated by the End statements. Now, try to apply the simple rules discussed in the previous section to the above algorithm and confirm that this algorithm possesses all characteristics of an algorithm.

We have not used any particular notation for scripting the algorithm. As we go along, we will reduce the description part of the steps by indicating the operations to be carried out symbolically. As such, there is no need to use any particular syntax for documentation of the algorithms.

### Decimal Base to Binary Base Conversion

The base of a number system is also called radix. While programmers will be comfortable with decimal numbers, the computer system uses binary number system internally. Let us evolve an algorithm for the conversion of a decimal number to binary number. This algorithm deals with whole numbers only.

Let us recall how the conversion takes place with an example.

Let us convert 19 into binary

| Divisor | Dividend | Remainder |
|---------|----------|-----------|
| 2 | 19 | |
| 2 | 9 | 1 |
| 2 | 4 | 1 |
| 2 | 2 | 0 |
| 2 | 1 | 0 |
| 0 | | 1 |

The equivalent of 19 in binary is 10011.

Therefore, when we divide it by 2, the first remainder is the least significant bit (LSB) and the last remainder is the most significant bit (MSB). For simplicity, let us assume that we convert them into 8-bit numbers.

The algorithm below gives the method of converting a decimal number to an array of bits.

### 2. Algorithm for decimal to binary conversion

```
Dec_to_Bin (int num)
Step 1 : Store the decimal number in integer variable num
Step 2 : Declare an array b of size 8 to store 8 bits
Step 3 : int I = 0
Step 4 : While (I <= 7)
         { b[I] = num % 2 ;
           write b [I] ;
           num = num/2 ;
           I = I + 1 ;
         }
Step 5 : END
```

We are using a while loop in the above program. When the associated condition is satisfied, in this case (I <= 7), the block of statements following the "while" will be executed. A block begins with an opening brace and ends with a closing brace. In this case, there are four statements in the block.

Let us evaluate what happens in the write operation in each iteration of the while loop.

```
Iteration 1 b [ 0 ] = 19 % 2 = 1
Iteration 2 b [ 1 ] = 9 % 2 = 1
Iteration 3 b [ 2 ] = 4 % 2 = 0
Iteration 4 b [ 3 ] = 2 % 2 = 0
Iteration 5 b [ 4 ] = 1 % 2 = 1
Iteration 6 b [ 5 ] = 0 % 2 = 0
Iteration 7 b [ 6 ] = 0 % 2 = 0
```

Therefore, 19_{10} = 0010011
