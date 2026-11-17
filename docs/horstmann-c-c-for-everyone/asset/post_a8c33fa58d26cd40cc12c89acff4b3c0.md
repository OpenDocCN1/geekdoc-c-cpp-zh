
This yields the correct answer. The number 123 has 3 digits.

| count | n |
|---|---|
| 1 | 100 |
| 2 | 10 |

This yields the wrong answer. The number 100 also has 3 digits. The loop condition should have been

```
while (temp > 10)
```

- **11.**
  ```
  int year = 1;
  while (year <= nyears)
  {
      balance = balance * (1 + RATE / 100);
      cout << setw(4) << year << setw(10) << balance << endl;
      year++;
  }
  ```

- **12.** 11 numbers: 10 9 8 7 6 5 4 3 2 1 0

- **13.**
  ```
  for (int i = 10; i <= 20; i = i + 2)
  {
      cout << n << endl;
  }
  ```

- **14.**
  ```
  int sum = 0;
  for (int i = 1; i <= n; i++)
  {
      sum = sum + i;
  }
  ```

- **15.**
  ```
  for (int year = 1; balance <= 2 * INITIAL_BALANCE; year++)
  ```
  However, it is best not to use a for loop in this case because the loop condition does not relate to the year variable. A while loop would be a better choice.

- **16.**
  ```
  do
  {
      cout << "Enter a value between 0 and 100: ";
      cin >> value;
  }
  while (value < 0 || value > 100);
  ```

- **17.**
  ```
  int value = 100;
  while (value >= 100)
  {
      cout << "Enter a value < 100: ";
      cin >> value;
  }
  ```
  Here, the variable value had to be initialized with an artificial value to ensure that the loop is entered at least once.

- **18.** Yes. The do loop
  ```
  do { body } while (condition);
  ```
  is equivalent to this while loop:
  ```
  bool first = true;
  while (first || condition) { body; first = false; }
  ```

- **19.**
  ```
  int n;
  int sum = 0;
  do
  {
      cin >> x;
      sum = sum + x;
  }
  while (x != 0);
  ```

  ```
  int x = 0;
  int previous;
  do {
      previous = x;
      cin >> x;
      sum = sum + x;
  } while (previous != x);
  ```

21. No data

22. The first check ends the loop after the sentinel has been read. The second check ensures that the sentinel is not processed as an input value.

23. The while loop would never be entered. The user would never be prompted for input. Since count stays 0, the program would then print "No data".

24. The stream also fails. A more accurate prompt would have been: "Enter values, a key other than a digit to quit." But that might be more confusing to the program user who would need to now ponder which key to choose.

25. You don't know whether the input fails until after you try reading input.

### 26. Computing the average

```
Enter scores, Q to quit: 90 80 90 100 80 Q
The average is 88
(Program exits)
```

### 27. Simple conversion

```
Your conversion question: How many in are 30 cm? / Only one value can be converted.
30 cm = 11.81 in
(Program exits) Run program again for another question
```

```
Unknown unit
Your conversion question: How many inches are 90 cm?
Unknown unit: inches
Known units are in, ft, mi, mm, cm, m, km, oz, lb, g, kg, tsp, tbsp, pint, gal
(Program exits)
```

```
Program doesn't understand question syntax
Your conversion question: What is an angström?
Please formulate your question as "How many {unit} are {value} {unit}?"
(Program exits)
```

### 28. One score is not enough

```
Enter scores, Q to quit: 90 Q
Error: At least two scores are required.
(Program exits)
```

29. It would not be possible to implement this interface using the C++ features we have covered up to this point. There is no way for the program to know when the first set of inputs ends. (When you read numbers with cin >> value, it is your choice whether to put them on a single line or multiple lines.)

### 30. Comparing two interest rates

| Year | 5% | 10% |
|------|------|------|
| 0 | 10000.00 | 10000.00 |
| 1 | 10500.00 | 11000.00 |
| 2 | 11025.00 | 12100.00 |
| 3 | 11576.25 | 13310.00 |
| 4 | 12155.06 | 14641.00 |
| 5 | 12762.82 | 16105.10 |

31. The total is zero.

```
double total = 0;
double input;
while (cin >> input)
{
    if (input > 0) { total = total + input; }
}
```

33. position is str.length().

34. The loop will stop when a match is found, but you cannot access the match because position is not defined outside the loop.

### 35. Start the loop at the end of string:

```
bool found = false;
int position = str.length() - 1;
while (found && position >= 0)
{
    string ch = str.substr(position, 1);
    if (ch == "") { found = true; }
    else { position--; }
}
```

36. Unless the input contains zero or negative numbers, the smallest value is incorrectly computed as 0.

37. When executing cin >> previous, cin fails and previous is unchanged. The statement cin >> input also fails, and the while loop is never entered.

38. All values in the inner loop should be displayed on the same line.

**39.** Change lines 14, 19, and 31 to `for (int n = 0; n <= NMAX; n++)`. Change `NMAX` to 5.

**40.** The outer loop is executed 10 times, and the inner loop 6 times.

**41.** 0123
1234
2345

```
for (int i = 1; i <= 3; i++)
{
    for (int j = 1; j <= 4; j++)
    {
        cout << "[]";
    }
    cout << endl;
}
```

**43.** Compute `rand() % 2`, and use 0 for heads, 1 for tails, or the other way around.

**44.** Compute `rand() % 4` and associate the numbers 0 ... 3 with the four suits. Then compute `rand() % 13` and associate the numbers 0 ... 12 with Jack, Ace, 2 ... 10, Queen, and King.

**45.** It is required for calling the `time` function.

**46.** The call will produce a value between 2 and 12, but all values have the same probability. When throwing a pair of dice, the number 7 is six times as likely as the number 2. The correct formula is
`int sum = rand() % 6 + rand() % 6 + 2;`

**47.** `rand() * 100.0 / RAND_MAX`

This page intentionally left blank

## CHAPTER 5
FUNCTIONS

![](img/a735f9b626e35f219906b2e4385b73b7_220_0.png)

## CHAPTER GOALS

- To be able to implement functions
- To become familiar with the concept of parameter passing
- To appreciate the importance of function comments
- To develop strategies for decomposing complex tasks into simpler ones
- To be able to determine the scope of a variable
- To recognize when to use value and reference parameters

## CHAPTER CONTENTS

- 5.1 FUNCTIONS AS BLACK BOXES 194
- 5.2 IMPLEMENTING FUNCTIONS 196
- Syntax 5.1: Function Definition 197
- Programming Tip 5.1: Function Comments 199
- 5.3 PARAMETER PASSING 199
- Programming Tip 5.2: Do Not Modify Parameter Variables 201
- 5.4 RETURN VALUES 202
- Common Error 5.1: Missing Return Value 203
- Special Topic 5.1: Function Declarations 203
- How To 5.1: Implementing a Function 204
- Worked Example 5.1: Matching and Replacing Parts of a String
- Worked Example 5.2: Using a Debugger
- 5.5 FUNCTIONS WITHOUT RETURN VALUES 206
- 5.6 PROBLEM SOLVING: REUSABLE FUNCTIONS 208
- 5.7 PROBLEM SOLVING: STEPWISE REFINEMENT 210
- Programming Tip 5.3: Keep Functions Short 216
- Programming Tip 5.4: Tracing Functions 216
- Programming Tip 5.5: Stubs 217
- Worked Example 5.3: Calculating a Course Grade
- 5.8 VARIABLE SCOPE AND GLOBAL VARIABLES 218
- Programming Tip 5.6: Avoid Global Variables 220
- 5.9 REFERENCE PARAMETERS 220
- Programming Tip 5.7: Prefer Return Values to Reference Parameters 225
- Special Topic 5.2: Constant References 225
- 5.10 RECURSIVE FUNCTIONS (OPTIONAL) 226
- How To 5.2: Thinking Recursively 229
- Random Fact 5.1: The Explosive Growth of Personal Computers 230

![](img/a735f9b626e35f219906b2e4385b73b7_221_0.png)

Functions are a fundamental building block of C++ programs. A function packages a computation into a form that can be easily understood and reused. (The person in the image to the left is executing the function "make two cups of espresso".) In this chapter, you will learn how to design and implement your own functions. Using the process of stepwise refinement, you will be able to break up complex tasks into sets of cooperating functions.

### 5.1 Functions as Black Boxes

A function is a named sequence of instructions.

A function is a sequence of instructions with a name. You have already encountered several functions. For example, the function named pow, which was introduced in Chapter 2, contains instructions to compute a power x^y. Moreover, every C++ program has a function called main.

You call a function in order to execute its instructions. For example, consider the following program:

```
int main()
{
    double z = pow(2, 3);
    ...
}
```

By using the expression pow(2, 3), main calls the pow function, asking it to compute the power 2^2. The main function is temporarily suspended. The instructions of the pow function execute and compute the result. The pow function returns its result (that is, the value 8) back to main, and the main function resumes execution (see Figure 1).

![](img/a735f9b626e35f219906b2e4385b73b7_221_1.png)

Figure 1 Execution Flow During a Function Call
