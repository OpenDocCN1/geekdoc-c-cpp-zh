
printf("-xxx") prints -xxx
printf("-xxx" + 1) prints xxx

The expression ((flags & 0x4) != 0) returns a 0 or 1 depending on whether the bit is set.

The programmer is printing -word if the bit is set ("-word" + 0). The output is word if it is clear ("-word" + 1).

## Note

If you are going to be this clever in your code, comment it to tell the maintenance programmers how smart you are.

## Answer 109: The problem is the operator = function. It's defined as:

```
trouble operator = (const trouble &i_trouble)
{
    std::cout << "= operator called\n";
    data = i_trouble.data;
    return (*this);
}
```

The return value of this function is the class trouble. But there's a problem. Because the function does not return a reference, a copy of the variable has to be made. That means that the copy constructor has to be called. This calls the operator = function, which does the return, calling the copy constructor and so on.

The solution is to have the operator = function return a reference to the class:

```
trouble& operator = (const trouble &i_trouble)
```

## Answer 110: The initialization of log_file can call new. Of course, our new new uses the log_file, so the log_file may be used before it gets constructed, confusing the whole mess.

## Avoidance 43: Don't redefine the global new and delete unless you know what you are doing. Really know what you are doing. Even then don't do it.

## Answer 111: The problem is that the initialization order of global variable is not guaranteed. In this case, a_var assumes that std::cout is initialized. That may not be the case.

Let's assume the worse and assume that the initialization order is a_var, std::cout. In that case, a_var is created. The constructor is called and output a message to std::cout. Because std::cout has not been created yet, things get very confused and the program crashes.

## Answer 112: The problem is that MAX is defined to be literally the text "=10" That means that

```
for (counter=MAX; counter > 0; --counter)
```

expands to

```
for (counter ==10; counter > 0; --counter)
```

This does not initialize the counter (it merely compares counter to 10 and throws the result). Because the counter is not initialized we get a random number of greetings.

## Note

The GNU preprocessor sticks spaces around macro expansions so that the GNU version of the expansions:

```
for (counter = =10 ; counter > 0; --counter)
```

It's unfortunate that the good GNU technology is robbing us of the opportunity of debugging strangely failing programs.

## Answer 113: The space after the name DOUBLE makes this macro a simple text replacement macro. Thus,

```
#define DOUBLE (value) ((value) + (value))
```

causes DOUBLE to be replaced with:

```
(value) ((value) + (value))
```

Literally!

This means that the line

```
std::cout << "Twice " << counter << " is " << DOUBLE(counter) << '\n';
```

looks like:

```
std::cout << "Twice " << counter << " is " << (value) ((value) + (value)) (counter) << '\n';
```

(Indentation added.)

Solution: Define DOUBLE as

```
#define DOUBLE(value) ((value) + (value))
```

## Avoidance 44: Use inline functions instead of parameterized macros whenever possible. Example:

```
inline DOUBLE(const int value) {
return (value + value);
}
```

```
}
```

## Answer 114: The problem is that the optimizer feels free to rewrite the code. Some optimizers will stick variables in registers to make the code go faster. For example, one optimized version of this program looks like:

```
1 /******************************************************************
2 * sum -- Sum the sine of the numbers from 0 to *
3 * 0x3FFFFFFF. Actually we don't care *
4 * about the answer, all we're trying to *
5 * do is create some sort of compute *
6 * bound job so that the status monitor *
7 * can be demonstrated. *
8 *******************************************************************/
9 /* --- After the optimizer --- */
10 /* goes through with it */
11 static void sum(void)
12 {
13 static double sum = 0; /* Sum so far */
14 register int reg_counter = counter;
15
16 for (reg_counter = 0;
17 reg_counter < 0x3FFFFFFF; ++reg_counter)
18 {
19 sum += sin(double(reg_counter));
20 }
21 printf("Total %f\n", sum);
22 counter = reg_counter;
23 exit (0);
24 }
```

From this, we can see that counter is updated only after the program finishes. If we try to examine it at any time in the other thread we die.

The solution it to declare the variable volatile:

```
volatile int counter;
```

Then the compiler will make no assumptions about what it can do about it regarding optimization, and will generate code that keeps counter is kept up-to-date.

## Answer 115: I am trying to always make sure I delete the variable data before I overwrite it so I don't have a memory leak. I even delete the variable data in the following code:

```
34 // Copy constructor
35 v_string(const v_string &old)
36 {
37 if (data != NULL)
38 {
39 delete[] data;
40 data = NULL;
41 }
42 data = strdup(old.data);
43 }
```

This is the copy constructor. The first thing it does is to see if data has anything in it and, if so, delete it. But what could data possibly have in it? We just created the class and haven't initialized it yet. So we are deleting a random pointer and as a result, crashing. Properly written our copy constructor should be:

```
34      // Copy constructor
35      v_string(const v_string &old) :
36          data(strdup(old.data))
37      {}
```

## List of Sidebars

## Chapter 4: Everyday Problems

- Man Bytes Computer

- Oualline's Law of Computers

## Chapter 7: Classes with No Class

## Oualline's Law of Documentation

## Chapter 10: A Few Working Programs

## Ode to a Maintenance Programmer
