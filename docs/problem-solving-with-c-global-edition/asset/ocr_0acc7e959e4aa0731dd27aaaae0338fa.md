The following assignment statement converts the two digits that make up the cents part of the input amount to a single integer, which is stored in the local variable cents:

```
cents = digit_to_int(digit1) * 10 + digit_to_int(digit2);
```

After this assignment statement is executed, the value of cents is the number of cents in the input amount.

The helping function digit_to_int takes an argument that is a digit, such as '3', and converts it to the corresponding int value, such as 3. We need this helping function because the member function input reads the two digits for the number of cents as two values of type char, which are stored in the local variables digit1 and digit2. However, once the digits are read into the computer, we want to use them as numbers. Therefore, we use the function digit_to_int to convert a digit such as '3' to a number such as 3. The definition of the function digit_to_int is given in Display 11.3. You can simply take it on faith that this definition does what it is supposed to do and treat the function as a black box. All you need to know is that digit_to_int('0') returns 0, digit_to_int('1') returns 1, and so forth. However, it is not too difficult to see how this function works, so you may want to read the optional section that follows this one. It explains the implementation of digit_to_int.

Once the local variables dollars and cents are set to the number of dollars and the number of cents in the input amount, it is easy to set the member variable all_cents. The following assignment statement sets all_cents to the correct number of cents:

```
all_cents = dollars * 100 + cents;
```

However, this always sets all_cents to a positive amount. If the amount of money is negative, then the value of all_cents must be changed from positive to negative. This is done with the following statement:

```
if (negative)
    all_cents = -all_cents;
```

The member function output (Display 11.3) calculates the number of dollars and the number of cents from the value of the member variable all_cents. It computes the number of dollars and the number of cents using integer division by 100. For example, if all_cents has a value of 995 (cents), then the number of dollars is 995/100, which is 9, and the number of cents is 995%100, which is 95. Thus, $9.95 would be the value output when the value of all_cents is 995 (cents).

The definition for the member function output needs to make special provisions for outputting negative amounts of money. The result of integer division with negative numbers does not have a standard definition and can vary from one implementation to another. To avoid this problem, we have taken the absolute value of the number in all_cents before performing