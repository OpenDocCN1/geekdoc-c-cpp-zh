
## Functions

```cpp
5 //********************************************************
6 // Definition of function first *
7 // This function displays a message. *
8 //********************************************************

9 void first()
10 {
11 cout << "I am now inside the function first.\n";
12 }

13 //********************************************************
14 // Definition of function second *
15 // This function displays a message. *
16 //********************************************************

17 void second()
18 {
19 cout << "I am now inside the function second.\n";
20 }

21 //********************************************************
22 // Function main *
23 //********************************************************

24 int main()
25 {
26 cout << "I am starting in function main.\n";
27 first(); // Call function first
28 second(); // Call function second
29 cout << "Back in function main again.\n";
30 return 0;
31 }
```

## Program Output

I am starting in function main.
I am now inside the function first.
I am now inside the function second.
Back in function main again.

In lines 32 and 33 of Program 3, function main contains a call to first and a call to second:

first();
second();

Each call statement causes the program to branch to a function and then back to main when the function is finished. Figure 4 illustrates the paths taken by the program.

## Figure 4

![](img/ea048bc65e8ee21d98a0fbb890f80641_311_0.png)

Functions may also be called in a hierarchical, or layered, fashion. This is demonstrated by Program 4, which has three functions: main, deep, and deeper.

## Program 4

```cpp
1 // This program has three functions: main, deep, and deeper
2 #include <iostream>
3 using namespace std;
4
5 //***************************************************************
6 // Definition of function deeper *
7 // This function displays a message. *
8 //***************************************************************
9
10 void deeper()
11 {
12 cout << "I am now inside the function deeper.\n";
13 }
14
15 //***************************************************************
16 // Definition of function deep *
17 // This function displays a message. *
18 //***************************************************************
19
void deep()
{
    cout << "I am now inside the function deep.\n";
    deeper();      // Call function deeper
    cout << "Now I am back in deep.\n";
}

//********************************************************
// Function main                                                *
//********************************************************

int main()
{
    cout << "I am starting in function main.\n";
    deep();        // Call function deep
    cout << "Back in function main again.\n";
    return 0;
}
```

## Program Output

I am starting in function main.
I am now inside the function deep.
I am now inside the function deeper.
Now I am back in deep.
Back in function main again.

In Program 4, function main only calls the function deep. In turn, deep calls deeper. The paths taken by the program are shown in Figure 5.

## Figure 5

![](img/ea048bc65e8ee21d98a0fbb890f80641_312_0.png)

## Checkpoint

- 1. Is the following a function header or a function call?
  `calcTotal();`

- 2. Is the following a function header or a function call?
  `void showResults();`

- 3. What will the output of the following program be if the user enters 10?
  ```cpp
  #include <iostream>
  using namespace std;
  void func1()
  {
      cout << "Able was I\\n";
  }
  void func2()
  {
      cout << "I saw Elba\\n";
  }
  int main()
  {
      int input;
      cout << "Enter a number: ";
      cin >> input;
      if (input < 10)
      {
          func1();
          func2();
      }
      else
      {
          func2();
          func1();
      }
      return 0;
  }
  ```

- 4. The following program skeleton determines whether a person qualifies for a credit card. To qualify, the person must have worked on his or her current job for at least two years and make at least $17,000 per year. Finish the program by writing the definitions of the functions qualify and noQualify. The function qualify should explain that the applicant qualifies for the card and that the annual interest rate is 12%. The function noQualify should explain that the applicant does not qualify for the card and give a general explanation why.
  ```cpp
  #include <iostream>
  using namespace std;
  // You must write definitions for the two functions qualify
  // and noQualify.
  int main()
  {
      double salary;
      int years;
      cout << "This program will determine if you qualify\n";
      cout << "For our credit card.\n";
      cout << "What is your annual salary? ";
      cin >> salary;
      cout << "How many years have you worked at your ";
      cout << "current job? ";
      cin >> years;
      if (salary >= 17000.0 && years >= 2)
          qualify();
      else
          noQualify();
      return 0;
  }
  ```

## Function Prototypes

**CONCEPT:** A function prototype eliminates the need to place a function definition before all calls to the function.

Before the compiler encounters a call to a particular function, it must already know the function's return type, the number of parameters it uses, and the type of each parameter. (You will learn how to use parameters in the next section.)

One way of ensuring that the compiler has this information is to place the function definition before all calls to that function. This was the approach taken in Programs 1, 2, 3, and 4. Another method is to declare the function with a function prototype. Here is a prototype for the displayMessage function in Program 1:

```cpp
void displayMessage();
```

The prototype looks similar to the function header, except there is a semicolon at the end. The statement above tells the compiler that the function displayMessage has a void return type (it doesn't return a value) and uses no parameters.

> NOTE: Function prototypes are also known as function declarations.

> WARNING! You must place either the function definition or the function prototype ahead of all calls to the function. Otherwise the program will not compile.

Function prototypes are usually placed near the top of a program so the compiler will encounter them before any function calls. Program 5 is a modification of Program 3. The definitions of the functions first and second have been placed after main, and a function prototype has been placed after the using namespace std statement.

## Program 5

```cpp
// This program has three functions: main, first, and second.
#include <iostream>
using namespace std;

// Function Prototypes
void first();
void second();

int main()
{
   cout << "I am starting in function main.\n";
   first(); // Call function first
   second(); // Call function second
   cout << "Back in function main again.\n";
   return 0;
}

//********************************************************
// Definition of function first. *
// This function displays a message. *
//********************************************************

void first()
{
   cout << "I am now inside the function first.\n";
}

//********************************************************
// Definition of function second. *
// This function displays a message. *
//********************************************************

void second()
{
   cout << "I am now inside the function second.\n";
}
```

## Program Output

(The program's output is the same as the output of Program 3.)

When the compiler is reading Program 5, it encounters the calls to the functions first and second in lines 12 and 13 before it has read the definition of those functions. Because of the function prototypes, however, the compiler already knows the return type and parameter information of first and second.

> NOTE: Although some programmers make main the last function in the program, many prefer it to be first because it is the program's starting point.
