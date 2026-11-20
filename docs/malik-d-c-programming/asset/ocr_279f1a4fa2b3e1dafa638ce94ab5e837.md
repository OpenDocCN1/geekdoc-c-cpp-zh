```
cout << inches % 12 << " inch(es) << endl; //output
//remaining inches
return 0;
}
```

# Sample run:

100 inch(es) = 8 feet (foot) and 4 inch(es)

Note that each time you run this program, it will output the value of 100 inches. To convert some other value of inches, you need to edit this program and store a different value in the variable inches, which is not very convenient. Later in this chapter we will illustrate how to include statements in a program that will instruct the user to enter different values. However, if you are curious to know that at this point, then replace the statement

```
inches = 100; //store 100 in the variable inches
```

with the following statements and rerun the program:

```
cout << "Enter total inches and press Enter: "; //prompt
//the user to enter total inches
cin >> inches; //store the value entered by the user
//into the variable inches
cout << endl;
```

The modified program is available at the Web site accompanying this book and is named Example2_4 Modified.cpp.

Consider the following expressions, which you have been accustomed to working with since high school: -5, 8 - 7, 3 + 4, 2 + 3 * 5, 5 . 6 + 6 . 2 * 3, and x + 2 * 5 + 6 / y, where x and y are unknown numbers. These are examples of **arithmetic expressions**. The numbers appearing in the expressions are called **operands**. The numbers that are used to evaluate an operator are called the operands for that operator.

In expression -5, the symbol - specifies that the number 5 is negative. In this expression, - has only one operand. Operators that have only one operand are called **unary operators**.

In expression 8 - 7, the symbol - is used to subtract 7 from 8. In this expression, - has two operands, 8 and 7. Operators that have two operands are called **binary operators**.

**Unary operator:** An operator that has only one operand.

**Binary operator:** An operator that has two operands.

In expression 3 + 4, 3 and 4 are the operands for the operator +. In this expression, the operator + has two operands and is a binary operator. Moreover, in the expression +27, the operator + indicates that the number 27 is positive. Here, + has only one operand and so acts as a unary operator.

From the preceding discussion, it follows that - and + are both unary and binary arithmetic operators. However, as arithmetic operators, *, /, and % are binary and so must have two operands.