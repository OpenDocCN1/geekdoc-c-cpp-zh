
- 9.4.5 What is a function value type? (p. 422)
- 9.4.6 What are the two forms of the Return statement? (p. 423)

## 9.5 Type Coercion in Assignments, Argument Passing, and Return of a Function Value

In general, promotion of a value from one type to another does not cause loss of information. Think of promotion as the process of moving your baseball cards from a small shoe box to a larger shoe box. All of the cards still fit into the new box and there is room to spare. By comparison, demotion (or narrowing) of data values can potentially cause loss of information. Demotion is like moving a shoe box full of baseball cards into a smaller box—something has to be thrown out.

Demotion (narrowing) The conversion of a value from a “higher” type to a “lower” type according to a programming language’s precedence of data types. Demotion may cause loss of information.

Consider the assignment operation

```
v = e
```

where v is a variable and e is an expression. Regarding the data types of v and e, there are three possibilities:

- 1. If the types of v and e are the same, no type coercion is necessary.
- 2. If the type of v is “higher” than that of e, then the value of e is promoted to v’s type before being stored into v.
- 3. If the type of v is “lower” than that of e, the value of e is demoted to v’s type before being stored into v.

Demotion, which you can think of as shrinking a value, may cause loss of information:

- Demotion from a longer integral type to a shorter integral type (such as from long to int) results in discarding the leftmost (most significant) bits in the binary number representation. The result may be a drastically different number.
- Demotion from a floating-point type to an integral type causes truncation of the fractional part (and an undefined result if the whole-number part will not fit into the destination variable). The result of truncating a negative number varies from one machine to another.
- Demotion from a longer floating-point type to a shorter floating-point type (such as from double to float) may result in a loss of digits of precision.

Our description of type coercion in an assignment operation also holds for argument passing (the mapping of arguments onto parameters) and for returning a function value with a Return statement. For example, assume that INT_MAX on your machine is 32767 and that you have the following function:

```
void DoSomething( int n )
{
...
}
```

If the function is called with the statement

```
DoSomething(50000);
```

then the value 50000 (which is implicitly of type long because it is larger than INT_MAX) is demoted to a completely different, smaller value that fits into an int location. In a similar fashion, execution of the function

```
int SomeFunc( float x )
{
...
return 70000;
}
```

causes demotion of the value 70000 to a smaller int value because int is the declared type of the function return value.

One interesting consequence of implicit type coercion is the futility of declaring a variable to be unsigned, in hopes that the compiler will prevent you from making a mistake like this:

```
unsignedVar = -5;
```

The compiler does not complain at all. It generates code to coerce the **int** value to an unsigned **int** value. But if you now print out the value of **unsignedVar**, you’ll see a strange-looking positive integer. As we have pointed out before, unsigned types are most appropriate for advanced techniques that manipulate individual bits within memory cells. It’s best to avoid using **unsigned** for ordinary numeric computations.

To be safe, avoid implicit coercion whenever you can!

## BACKGROUND INFORMATION

## Ignoring a Function Value

![](img/bd41361c8cd4e736eeb035c1237fbe0f_588_0.png)

A peculiarity of the C++ language is that it lets you ignore the value returned by a value-returning function. For example, you could write the following statement in your program without any complaint from the compiler:

```
sqrt(x);
```

When this statement is executed, the value returned by sqrt is promptly discarded. This function call has absolutely no effect except to waste the computer’s time by calculating a value that is never used.

Clearly, this call to **sqrt** is a mistake. No programmer would write that statement intentionally. But C++ programmers occasionally write value-returning functions in a way that allows the caller to ignore the function value.

Consider this example from the C++ standard library. The library provides a function named remove, the purpose of which is to delete a file from the system. It takes a single argument—a C string specifying the name of the file—and returns a function value. This function value is an integer notifying you of the status: 0 if the operation succeeded, and nonzero if it failed. Here is how you might call the remove function:

```
status = remove("junkfile.dat");
if (status != 0)
PrintErrorMsg();
```

If you assume that the system always succeeds at deleting a file, you can ignore the returned status by calling remove as though it were a void function:

```
remove("junkfile.dat");
```

The remove function is sort of a hybrid between a void function and a value-returning function. Conceptually, it is a void function; its principal purpose is to delete a file, not to compute a value to be returned. Literally, though, it's a value-returning function. It does return a function value—the status of the operation (which you can choose to ignore).

In this book, we don't write hybrid functions. We prefer to keep the concept of a void function distinct from a value-returning function. Nevertheless, there are two reasons why every C++ programmer should know about the possibility of ignoring a function value. First, if you accidentally call a value-returning function as if it were a void function, the compiler won't prevent you from making the mistake. Second, you sometimes encounter this style of coding in other people's programs and in the C++ standard library. Several of the library functions are technically value-returning functions, but the function value is used simply to return something of secondary importance, such as a status value.

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_589_0.png)

- 9.5.1 What can occur with the demotion of a data value? (p. 433)
- 9.5.2 What happens when we assign a long value to an int value? (p. 433)
- 9.5.3 Give an example of automatic coercion that may be dangerous and lead to unexpected results. (p. 434)
- 9.5.4 What parts of a function are affected by type coercion? (p. 433)

## Problem-Solving Case Study

### Health Profile

**PROBLEM:** Your grandmother has just come back from the doctor's office and is confused about all the numbers that were used to evaluate her health. The nurse weighed her, took her blood pressure, noted her cholesterol levels from her lab work, and told her to sit down, because the doctor would be in to see her shortly. After half an hour the doctor came in, looked at your grandmother's chart, smiled, and said she was fine. In looking over the report she gave your grandmother, you realize that there could be a market for a program that explains this information to patients. You have a project due in your software engineering class, so you decide to write the program to do exactly that.

Before you can state the input and output from this program, you need to go to the Web and do some research. You find that there are two important types of cholesterol: high-density lipoprotein (HDL; good) and low-density lipoprotein (LDL; bad). The ratio of the two is also important. You find several references that give you interpretations for a range of HDL and LDL values.

The interpretation of your weight depends on a ratio of your weight to your size as represented in the body mass index (BMI). Good! You already have a program to calculate the BMI. Blood pressure is made up of two values: systolic and diastolic. When talking about blood pressure, the readings are usually given as “something” over “something,” such as 120/80. The first value is the systolic pressure, and the second value is the diastolic pressure. Now, you have enough information to determine the input.

**INPUT:** Patient's name, HDL, LDL, weight in pounds, height in inches, systolic pressure, and diastolic pressure.

**OUTPUT:** Patient's name, each of the input values, and interpretations of the cholesterol, weight, and blood pressure readings are written on file “Profile.”

**DISCUSSION:** The decomposition of this problem into tasks is very straightforward. The data values are prompted for, entered, and evaluated. The only question is whether to enter the data all at once and evaluate it or whether to have each evaluation module enter its own data. The principle of information hiding suggests that we embed the data-gathering process within the modules that evaluate the data. Here are the interpretations you found on the Web concerning cholesterol:

| HDL | Interpretation |
| --- | --- |
| < 40 | Too low |
| ≥ 40 and < 60 | Is okay |
| ≥ 60 | Excellent |
