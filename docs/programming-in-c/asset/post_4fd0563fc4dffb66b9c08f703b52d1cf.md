
```c
int b[16], c[16], i; /*global variables*/
int main()
{
    int num, bitfrom, bit_to, temp;
    void convert(int num);
    void build(int bitfrom, int bit_to);
    printf("Enter the number to be manipulated\n");
    scanf("%d", &num);
    printf("enter bit from and then bit to for change to 1\n");
    printf("MSB=16th bit, LSB 1st bit\n");
    scanf("%d%d", &bitfrom, &bit_to);
    /*Still this will give wrongly as from =4, to=8; This error
    can be corrected as follows:*/
    if (bit_to > bitfrom)
    {
        temp=bit_to;
        bit_to=bitfrom;
        bitfrom=temp;
    }
    convert(num);
    printf("\n binary number equal to number given by you\n");
    for (i=15; i>=0; i--)
    {
        printf("%d", b[i]);
    }
    build(bitfrom, bit_to);
    printf("\n binary number with changed bits\n");
    for (i=15; i>=0; i--)
    {
        printf("%d", b[i]);
    }
}
void convert(int a)
{
    for (i=0; i<=15; i++)
    {
        b[i]=a%2;
        a= a/2;
    }
}
void build(int bitfrom, int bit_to)
{
    for (i=0; i<=15; i++)
    {
        if (i >= (bit_to-1) && i <= (bitfrom-1))
            b[i]=1;
    }
}
```

```
Result of program
Enter the number to be manipulated
123
enter bit from and then bit to for change to 1
MSB=16th bit, LSB 1st bit
3 12
binary number equal to number given by you
0000000001111011
binary number with changed bits
0000111111111111
```

Let us see how it works using a simple example.

Let b = 1001

Let us assume that we want to convert bit 2 to bit 1 as 1.

Therefore, from bit b[bit_to-1] to b[bitfrom-1] as 1.

b[0]=1, b[1]=1, rest unchanged.

The changed number = 1011

Note here that we called LSB as the 1st bit and MSB as the 16th bit and given the bitfrom and bit_to. They will be 1 more than the actual element number in the array b. That is the reason, 1 has been subtracted in the program. The program takes care of operator errors. If we study the result, we will notice that bitfrom and bit_to have been interchanged, but the program was executed without interruption since it was designed to take care of such mistakes.

## Bit-wise Assignment Operators

These operators combine bit-wise operators and assignment operators. The assignment operator is always to the right of the bit-wise operator.

Let us see their usage with examples, assuming 6 bit numbers for simplicity.

Let x be 011010, i.e., x = 026 octal

### Usage of or and =

x |= 014 is equivalent to

x = x | 014

014 = 001100

The OR of x and 014 = 011110

Therefore, x|=014 is equal to 036 octal.

Let us see the usage of other bit-wise assignment operators as well

### Use of & and =

Let x = 066 = 110 110

x &= 044 means x = x & 044, 044 = 100100

therefore the AND of x and 044 = 100100 = 044

Let x = 055 = 101 101

x &= 020 means

x = x & 020

020 = 010000

x & 020 = 0000000 = 0

^= Operator

x ^= a means

x = x ^ a Let x be 11001

a be 01110

x ^ a = 10111. Therefore, x = 1011

>>= operator

x >>= a means

x = x >> a

or x >>= 2 means

x = x >> 2

if x = 10110, it will be shifted right twice. Therefore, x = 00101.

## Significance of the COMMA

We can use comma to declare more than one data type. For instance, we may code without using the comma as given below:

```
int a; int b;
```

Instead, we can write int a, b;

We have combined two statements into one, and can similarly combine the following three declarations into one:

```
int a = 10; int b = 0; int c = 20.
```

Alternatively, we can write int a = 10, b = 0, c = 20;

Notice, however, that we are combining the same data type. This is a trivial use of the comma, as we have done over a number of programs. A more important application is in the for statement.

Usually, we write

```
for(exp1; exp2; exp3) s1;
```

We can give two expressions instead of one by using a comma. For instance

```
for(exp1, exp2, exp3, exp4; exp5) s1;
```

We can take an example

```
for(i=0, j=n; i<=p, j>=i; i++, j--) s1;
```

Here s1 will be executed with i=0 and j=n as initial values. After each iteration, i will be incremented and j will be decremented. Here s1 will be executed till i<=p and j>=i. Even if one of the conditions is false, the program will come out of the loop.

## SUMMARY

In this chapter, the additional features of data types were seen. The basic types, such as `int` and `float`, have a number of variations as discussed in the previous chapters. The most interesting feature of C is the automatic type conversion when two different data types are mixed, either mistakenly or intentionally. The compiler follows certain rules when mixing of data types are encountered. The rules are given below:

- (a) In an expression, if there are two different types of operators, one of them must be converted. Since conversion of a data type of higher width to lower width will cause loss of data, the other obvious conversion is carried out. The lower width data type is converted into larger width data type to match both the operands. Hence, if a `long double` and `double` are encountered in a single expression, both will be converted to `long double`. If an `int` and `float` are encountered, the `int` will be converted to `float`.

- (b) In case of the assignment statement, the resultant value in RHS is converted to the format of the operand in LHS. However, in such conversion, converting a wider data type to a narrower data type will cause truncation of data. The vice versa will not cause any trouble.

Typecasting is the conversion of a data type to the desired form at the desired places by prefixing the new data type like `(float) x` where `x` was not declared as a float. However the original declaration of `x` will hold good at all other places. This is a selective type conversion.

Until now, we have not specifically declared the storage class of the data types. There are four storage class specifiers as given below:

- * static
- * extern
- * auto
- * register

The `auto` and `register` types are local to the blocks where defined. The `static` variable is local to the function and `extern` is a global variable type. Unless otherwise defined, a variable declared in a function is considered to be auto. A register variable is stored in the register of the CPU and hence should be used sparingly. The other three are memory variables. `Register` and `auto` variables have similar features. Their initial values will be unpredictable or garbage values. The initial values of static and global variables are zero, unless otherwise assigned. The life of a static variable is till the end of the execution of the program, unlike auto/register variables, which lose their values when the program comes out of the block in which they are defined. When the program re-enters a function, static variables have the values, which they had when the program was in the function last, but, the auto variables start afresh as if they are called for the first time. The external variable is transparent in the entire program unless a function uses another local variable of the same name. Therefore local variables have precedence over the global variable in a function. Global variables are available from the place where they are defined till the end of the program. The global or `extern` variables when declared on top of the program before all functions are easily identifiable. Hence they need not be specified as `extern` and the storage class specifier is not necessary at such places.

There are some more complicated rules for declaring storage class specifiers, which are omitted for simplicity. The programmer can manage with the rules already covered without any difficulty. When the storage class specifiers are not explicitly stated, the compiler assumes the type depending on the context. This is the reason we were able to code 50 programs without specifying the storage class without any difficulty.

In this chapter bit-wise operators which operate on bit representation of numbers were discussed. These are very useful for interacting with hardware, which understands only bits, whereas the software handles numbers in terms of bytes. These features allow programmers to write low level programming in c.

There are six bit-wise operators as given below:

- & bit-wise and
- | bit-wise or
- ~ bit-wise one's complement
- ^ bit-wise exclusive or
- << left shift
- >> right shift

As in +=, we can also have bit-wise assignment operators. All unary bit-wise operators can be written in this form.

We also discussed the use of the comma in program code. This is useful, particularly in the for loop for writing more than one expression for each of the three expressions.

## REVIEW QUESTIONS

- 1. Say true or false:
  - (a) A register variable is the only one which is not stored in memory.
  - (b) A register variable is very suitable to store a long double.
  - (c) All auto variables are initialized to zero automatically.
  - (d) Type extern represents global variables.
  - (e) Global variables are usually declared at the end of the program file.
  - (f) char is a modified type of integer and not a basic type.
  - (g) A wider data type is always converted to a narrower data type due to type conversion.
  - (h) Type casting is conversion of the data type.
  - (i) After type casting, the data type permanently gets converted to the new type.
  - (j) An auto variable is local to the block.
  - (k) The value of a static variable is lost after the program leaves the function.
  - (l) The properties of register and auto variables are identical except for the storage location.
  - (m) Local variables take precedence over global variables.
  - (n) The identifier of a local variable and global variable can be identical.
  - (o) && and & have the same meaning in C.
  - (p) The right shift operator has to be followed by an integer.
  - (q) A left shift operator shifts the value to the left of it by the number of times specified on its right.
  - (r) If global variables are specified before main(), the storage class specifier need not be given.
  - (s) Auto variables in different functions can use the same name.
  - (t) Typecasting has to follow the variable name.
  - (u) If an expression contains a long int and a long double, the long int will be converted to long double.
