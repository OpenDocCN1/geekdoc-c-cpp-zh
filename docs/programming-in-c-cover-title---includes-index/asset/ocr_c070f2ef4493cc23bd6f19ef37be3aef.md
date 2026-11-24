```
{
    error err;
    err=error;
    switch(err)
    {
        case 1: printf("Some warnings are there\n"); break;
        case 2: printf("Some error occurred\n"); break;
        case 3: printf("Some exception is there\n");
    }
}
```

No, the mentioned piece of code is syntactically incorrect and on compilation leads to “Multiple declarations for “error” error. The compiler shows an error because based upon the context, it is not able to distinguish between the use of error as an alias name in the declaration statement error err; and error as an enumeration constant in the assignment statement err=error.

28. What is the efficient way to store flag values? Flags refers to one or more bits that are used to store a value that has an assigned meaning. Flags are generally used to control or indicate the outcome of different operations. For example, the carry flag of microprocessor is set to 1 if an addition operation generates a carry out of the most significant bit position. Similarly, the zero flag is set to 1 when the result of an operation is zero (e.g. subtraction of two equal numbers). Flags can be efficiently stored by making the use of bit fields.

Backward Reference: Refer Section 9.11 for more details.

29. What are unnamed bit-fields? Why they are used? Bit-fields with length 0 are known as unnamed bit-fields. Unnamed bit-fields are used for the alignment purposes. An unnamed bit-field indicates that the next field should be placed in a separate unit and not with the previous field in the same unit.

30. ‘Use of standard library functions increase the size of the executable file but the use of interrupt functions does not increase the size of the executable file’. Is this statement true? No. This statement is false. The Turbo C Library functions also use the interrupts and were written by programmers. The only difference between the library functions and the interrupts is in the ease of usage. The library functions are easier to use and are more flexible as compared to interrupts.

# Code Snippets

Determine the output of the following code snippets. Assume that the inclusion of the required header files has been made and there is no prototyping error due to them.

```
31. struct book
{
    char title[20];
    char author[20];
    int pages;
    float price;
};
main()
```