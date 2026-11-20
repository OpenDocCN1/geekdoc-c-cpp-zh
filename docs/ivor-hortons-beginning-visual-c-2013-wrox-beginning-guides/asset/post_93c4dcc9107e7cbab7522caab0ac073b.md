
## Program Input

After declaring some integer variables, the next four statements in the program handle input from the keyboard:

```
cout << endl
       << "Enter the height of the room in inches: ";
cin >> height;
cout << endl
       << "Now enter the length and width in inches: ";
cin >> length >> width;
```

You write text to cout to prompt for the input required, and then read the input from the keyboard using cin, the standard input stream. You first obtain the value for height and then read length and width, successfully. In a practical program, you would need to check for errors and possibly make sure that the input values are sensible, but you don't have enough knowledge to do that yet!

## Calculating the Result

You have four statements involved in calculating the number of standard rolls of wallpaper required for the size of the room:

```
strips_per_roll = rolllength / height;   // Get number of strips in a roll
perimeter = 2.0*(length + width);        // Calculate room perimeter
strips_reqd = perimeter / rollwidth;     // Get total strips required
nrolls = strips_reqd / strips_per_roll;  // Calculate number of rolls
```

The first statement calculates the number of strips of paper with a length corresponding to the height of the room that you can get from a standard roll, by dividing one into the other. So, if the room is 8 feet high, you divide 96 into 396, which would produce the floating-point result 4.125. There is a subtlety here. The variable where you store the result, strips_per_roll, is type int, so it can store only integers. Any floating-point value that is to be stored as an integer is rounded down to the nearest integer, 4 in this case, and this value is stored. This is actually the result you want here because, although they may fit under a window or over a door, fractions of a strip are best ignored when estimating.

The conversion of a value from one type to another is called type conversion. This particular example is an implicit type conversion, because the code doesn't explicitly state that a conversion is needed, and the compiler has to supply it. The two warnings you got during compilation were because information could be lost as a result of the implicit conversions that were inserted to change values from one type to another.

You should beware when your code necessitates implicit conversions. Compilers do not always supply a warning that an implicit conversion is being made, and if you are assigning a value of one type to a variable of a type with a lesser range of values, there is a danger that you will lose information. If there are implicit conversions in your program that you have included accidentally, they may represent bugs that may be difficult to locate.

Where a conversion that may result in the loss of information is unavoidable, you should specify the conversion explicitly to demonstrate that it is no accident. You do this by making an explicit type conversion or cast of the value on the right of the assignment to int, so the statement would become:

```
strips_per_roll = static_cast<int>(rollLength / height); // Get number
// of strips in
// a roll
```

The addition of `static_cast<int>` with the parentheses around the expression on the right tells the compiler that you want to convert the value of the expression between the parentheses to the type between the angled brackets, `int`. Although you still lose the fractional part of the value, the compiler assumes that you know what you are doing and will not issue a warning. You’ll see more about `static_cast<>()` and other type conversions later in this chapter.

Note how you calculate the perimeter of the room in the next statement. To multiply the sum of the `length` and the `width` by 2.0, you enclose the expression summing the two variables between parentheses. The parentheses ensure that the addition is performed first and the result is multiplied by 2.0 to produce the value for the perimeter. You can use parentheses to make sure that a calculation is carried out in the order you require because expressions in parentheses are always evaluated first. Where there are nested parentheses, the expressions within the parentheses are evaluated in sequence, from the innermost to the outermost.

The third statement that calculates how many strips of paper are required to cover the room uses the same effect that you saw in the first statement: the result is rounded down to the nearest integer because it is stored in the integer variable, `strips_reqd`. This is not what you need in practice. It would be best to round up for estimating, but you don’t have enough knowledge to do this yet. Once you have read the next chapter, you can come back and fix it!

The last arithmetic statement calculates the number of rolls needed by dividing the number of strips required (an integer) by the number of strips in a roll (also an integer). Because you are dividing one integer by another, the result has to be an integer, and any remainder is ignored. This would still be the case if the `nrolls` was floating-point; the integer value resulting from the expression would be converted to floating-point form before it was stored in `nrolls`. The result that you obtain is essentially the same as if you had produced a floating-point result and rounded down to the nearest integer. Again, this is not what you want, so if you want to use this, you will need to fix it.

## Displaying the Result

The following statement displays the result of the calculation:

```
cout << endl
<< "For your room you need " << nrolls << " rolls of wallpaper."
<< endl;
```

This is a single output statement spread over three lines. It first outputs a newline character and then the text string "For your room you need". This is followed by the value of the variable `nrolls` and, finally, the text string " rolls of wallpaper.". As you see, output statements are very easy. You could have written the statement using escape characters for the newlines:

```
cout << "\nFor your room you need " << nrolls << " rolls of wallpaper.\n";
```

Finally, the program ends when this statement is executed:

```
return 0;
```

The value zero here is a return value that will be returned to the operating system. You will learn more about return values in Chapter 5.

### Calculating a Remainder

You saw that dividing one integer value by another produces an integer result that ignores any remainder, so 11 divided by 4 gives the result 2. Because the remainder after division can be of great interest, particularly when you are dividing cookies amongst children for example, C++ provides a special operator, %, for this. The following statements handle the cookie-sharing problem:

```
int residue {}, cookies {19}, children {5};
residue = cookies % children;
```

residue will end up with the value 4, which is the number left after dividing 19 by 5. To calculate how many cookies each child receives, you just use division, as in the statement:

```
each = cookies / children;
```

### Modifying a Variable

It's often necessary to modify the current value of a variable by incrementing it or doubling it. You could increment count using the statement:

```
count = count + 5;
```

This adds 5 to the current value of count and stores the result back in count, so if count started out as 10, it would end up as 15.

You have an alternative, shorthand way of writing the same thing:

```
count += 5;
```

This says, “Take the value in count, add 5 to it, and store the result back in count.” You can use other operators with this notation:

```
count *= 5;
```

This multiplies the current value of count by 5 and stores the result back in count. In general, you can write statements of the form:

```
lhs op= rhs;
```

lhs stands for any legal expression for the left-hand side of the statement and is usually (but not necessarily) a variable name.

rhs stands for any legal expression on the right-hand side of the statement.

op is any of the following operators:

| + | - | |
|---|---|---|
| * | / | % |
| << | >> | |
| & | ^ | \| |

You have already met the first five of these operators, and you'll see the others, which are the shift and logical operators, later in this chapter.

The general form of the statement is equivalent to this:

```
lhs = lhs op (rhs);
```
