# Program 6-13 (continued)

```
16 // Indicate whether it is even or odd
17 if (isEven(val))
18 cout << val << " is even.\n";
19 else
20 cout << val << " is odd.\n";
21 return 0;
22 }
23
24
25 /*************************************************************
26 * isEven *
27 * This Boolean function tests if the integer argument *
28 * it receives is even or odd. It returns true if the *
29 * argument is even and false if it is odd. *
30 *************************************************************/
31 bool isEven(int number)
32 {
33 if (number % 2 == 0)
34 return true; // The number is even if there's no remainder
35 else
36 return false; // Otherwise, the number is odd
37 }
```

**Program Output with Example Input Shown in Bold**
Enter an integer and I will tell you if it is even or odd: **5[Enter]**
5 is odd.

Notice how the isEven function is called in line 18 with the following statement:
if (isEven(val))

Recall from Chapter 4 that this is asking if the function call isEven(val) returned the value true. When the if statement executes, isEven is called with val as its argument. If val is even, isEven returns true; otherwise it returns false.

Notice also how the isEven function that begins on line 31 uses an if statement to return either the value true or the value false. There are several other ways this function could have been written. Let's compare three different ways to write it.

| // Program 6-13 code
bool isEven(int number)
{
 if (number % 2 == 0)
 return true;
 else
 return false;
} | // Version 2
bool isEven(int number)
{
 bool answer;
 if (number % 2 == 0)
 answer = true;
 else
 answer = false;
 return answer;
} | // Version 3
bool isEven(int number)
{
 bool answer = false;
 if (number % 2 == 0)
 answer = true;
 return answer;
} |