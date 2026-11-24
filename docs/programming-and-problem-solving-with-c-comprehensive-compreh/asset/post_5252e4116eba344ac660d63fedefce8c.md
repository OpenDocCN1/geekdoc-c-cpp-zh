
The Abacus (which appeared in the sixteenth century) was the first calculator. In the middle of the seventeenth century Blaise Pascal, a French mathematician, built and sold gear-driven mechanical machines which performed whole number addition and subtraction. (Yes, the language Pascal is named for him.) Later in the seventeenth century a German mathematician Gottfried Wilhelm von Leibnitz built the first mechanical device designed to do all four whole number operations: addition, subtraction, multiplication and division. The state of mechanical gears and levers at that time was such that the Leibnitz machine was not very reliable.

## Expected Results

- Total number of alphanumeric characters: 527
- Number of uppercase letters: 15
- Number of lowercase letters: 512
- Number of digits: 0
- Number of characters ignored: 5 (two pairs of parentheses and a hyphen)
- Number of words: 96
- Number of sentences: 5
- Average word length: 5.489
- Average sentence length: 19.2

## Output from the Program

Total number of alphanumeric characters: 527
Number of uppercase letters: 15
Number of lowercase letters: 512
Number of digits: 0
Number of characters ignored: 5
Number of words: 100
Number of sentences: 5
Average word length: 5.27
Average sentence length: 20.00

The number of words, average word length, and average sentence length are wrong. You recount the number of words and again come up with 96. You took care of the case where end-of-sentence markers end words by adding the number of sentences to the number of words. But endOfWord wasn't reset when

```
case EOS : counters.sentence++;
endOfWord = true;
break;
```

When you rerun the program, you get this output:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_682_0.png)

The number of words is still off by one. Now you see it. You counted “gear-driven” as two words; the program counts it as one. You are asked to examine a solution to this problem in the Case Study Follow-Up Exercises.

## Testing and Debugging

## Coping with Input Errors

Several times in this book, we’ve had our programs test for invalid data and write error messages if they encountered incorrect input. Writing an error message is certainly necessary, but it is only the first step in handling errors. We must also decide what the program should do next. The problem itself and the severity of the error should determine which action is taken in any error condition. The approach taken also depends on whether the program is being run interactively.

In a program that reads its data only from an input file, there is no interaction with the person who entered the data. The program, therefore, should try to account for the bad data items, if at all possible.

If the invalid data item is not essential, the program can skip it and continue; for example, if a program averaging test grades encounters a negative test score, it could simply skip the negative score. If an educated guess can be made about the probable value of the bad data, it can be set to that value before being processed. In either event, a message should be written stating that an invalid data item was encountered and outlining the steps that were taken. Such messages form an exception report.

If the data item is essential and no guess is possible, processing should be terminated. A message should be written to the user containing as much information as possible about the invalid data item.

In an interactive environment, the program can prompt the user to supply another value. The program should indicate to the user what is wrong with the original data. Another possibility is to write out a list of actions and ask the user to choose among them.

These suggestions on how to handle bad data assume that the program recognizes bad data values. There are two approaches to error detection: passive and active. Passive error detection leaves it to the system to detect errors. This may seem easier, but the programmer relinquishes control of processing when an error occurs. An example of passive error detection is the system's division-by-zero error.

Active error detection means that the program checks for possible errors and determines an appropriate action if an error occurs. An example of active error detection would be to read a value and use an If statement to see if the value is 0 before dividing it into another number.

## Debugging with Pointers

Programs that use pointers are more difficult to write and debug than programs without pointers. Indirect addressing never seems quite as “normal” as direct addressing when you want to get at the contents of a variable.

The errors most commonly associated with the use of pointer variables are as follows:

- 1. Confusing the pointer variable with the variable it points to.
- 2. Trying to dereference the NULL pointer or an uninitialized pointer.

Let's look at each of these potential problems in turn.

If `ptr` is a pointer variable, care must be taken not to confuse the expressions `ptr` and `*ptr`. The expression `ptr` accesses the variable `ptr` (which contains a memory address). The expression `*ptr` accesses the variable that `ptr` points to.

- `ptr1 = ptr2` Copies the contents of `ptr2` into `ptr1`.
- `*ptr1 = *ptr2` Copies the contents of the variable pointed to by `ptr2` into the variable pointed to by `ptr1`.
- `*ptr1 = ptr2` Illegal—one is a pointer and one is a variable being pointed to.
- `ptr1 = *ptr2` Illegal—one is a pointer and one is a variable being pointed to.

The second common error is to dereference the **NULL** pointer or an uninitialized pointer. On some systems, an attempt to dereference the **NULL** pointer produces a run-time error message such as **NULL POINTER DEREFERENCE**, followed immediately by termination of the program. When this event occurs, you have at least some notion of what went wrong with the program. The situation is worse, though, if your program dereferences an uninitialized pointer. In the code fragment

```
int num;

int* intPtr;

num = *intPtr;
```

the variable intPtr has not been assigned any value before we dereference it. Initially, it contains some meaningless value such as 315988, but the computer does not know that it is meaningless. The machine simply accesses memory location 315988 and copies whatever it finds there into num. There is no way to test whether a pointer variable contains an undefined value. The only advice we can give for avoiding this problem is to check the code carefully to make sure that every pointer variable is assigned a value before being dereferenced.

## Testing and Debugging Hints

- 1. Avoid using unnecessary side effects in expressions. The test

```
if ((x = y) < z)
...
```

is less clear and more prone to error than the equivalent sequence of statements

```
x = y;
if (y < z)
...
```

Also, if you accidentally omit the parentheses around the assignment operation, like this:

```
if (x = y < z)
```

then, according to C++ operator precedence, x is not assigned the value of y. Instead, it is assigned the value 1 or 0 (the coerced value of the Boolean result of the relational expression y < z).

- 2. Programs that rely on a particular machine's character set may not run correctly on another machine. Check which character-handling functions are supplied by the standard library used by the machine on which the program is run. Functions such as `tolower`, `toupper`, `isalpha`, and `iscntrl` automatically account for the character set being used.

- 3. If your program increases the value of a positive integer and the result suddenly becomes a negative number, you should suspect integer overflow. On most computers, adding 1 to `INT_MAX` yields `INT_MIN`, a negative number.

- 4. Consider using enumeration types to make your programs more readable, understandable, and modifiable.

- 5. Avoid anonymous data typing. Give each user-defined type a name.

- 6. Enumeration type values cannot be input or output directly.

- 7. The declarations of a `struct` type must end with semicolons.

- 8. Be sure to specify the full member selector when referencing a component of a `struct` variable or class object.

- 9. To declare two pointer variables in the same statement, you must use

```
int *p, *q;
```

You cannot use

```
int* p, q;
```
