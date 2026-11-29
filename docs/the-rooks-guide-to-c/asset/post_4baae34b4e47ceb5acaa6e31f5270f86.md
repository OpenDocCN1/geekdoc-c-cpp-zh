
## 4.1 Review Questions

- 1. Which of the following is an incorrect way to assign a value to a variable x of type **int**?

  (a) 7 = x;
  (b) **int** x = 7;
  (c) **int** x(7);
  (d) x = 7;

- 2. Which of the following is an incorrect way to assign a value to a variable of type **string**?

  (a) **string** myString = "word";
  (b) **string** myString = 'word';
  (c) myString = "word";

- 3. Is the following code incorrect? If so, why? If it is correct, why?

  ```cpp
  int x = 6, y;
  char myChar = 'x';
  y = myChar + x;
  ```

- 4. Write a program that declares two **int** variables and two **double** variables. Add and subtract five from each of your declared integer variables. Then add and subtract 7.32 from your **double** variables. Then output each of your results to the screen.

## 4.2 Review Answers

- 1. **a. When we store a value in a variable, the variable goes on the left of the assignment operator, and the value being stored in that variable goes to the right of the assignment operator.**

- 2. **b. String literals must be surrounded by double quotes, not single quotes; single quotes are used for single characters like 'b'.**

- 3. The code is incorrect. This will probably not produce the expected result; it tries to add an **int** and a **char** and store that value in a variable of type **int**.

## Chapter 5

### Output

Output in C++ is done with the object `cout` (“console **output**”). The object `cout` prints useful information to the screen for the user. For example, if we wanted to prompt the user with *Type in your name*: we would use `cout`. `cout` is extremely important when you are starting to learn C++ as it gives you the ability to display the current state of any variable and provide user feedback at any point in your program. Let’s make a program that outputs something to the screen:

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!";
    return 0;
}
```

The symbol `<<` is called the **insertion operator** and is needed between `cout` and what you want to display to the screen. In this case, we are displaying a string literal `"Go Cadets!"`. As you know, every statement in C++ ends with a semi-colon, and this one is no exception.

What if we want to print more, though?

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!";
    cout << "You can do it!";
    return 0;
}
```

Try to compile and run that. It works, but it's not really the desired output. You should get:

Go Cadets!You can do it!

How do we get those on a different line? One of the ways we can do it is to use the object `endl`. `endl` means "end line", and is used when you want to end one line and start over on the next—it's like hitting enter on your keyboard. You will also need another insertion operator between the string literal and the `endl`. Putting all of this together looks like this:

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!" << endl;
    cout << "You can do it!";
    return 0;
}
```

This prints:

Go Cadets!
You can do it!

That works a bit more as intended. Alternatively, we can combine the two lines that use `cout` into a single one like this:

`cout << "Go Cadets!" << endl << "You can do it!";`

Another way we can accomplish this, without needing another insertion operator, is with the special character `'\n'`. `'\n'` is a newline character; it prints a new line just like the `endl` object.

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!\nYou can do it!";
    return 0;
}
```

This prints:

Go Cadets!
You can do it!

Another thing we can use with the console output object is the special character `'\t'`. Printing this character is the same as pressing the tab key on your keyboard, and is used for indentation and formatting. Let’s look at an example that uses the newline character, the tab character, and some text:

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "\tGo Cadets!\nYou can do it!";
    return 0;
}
```

This code prints:

    Go Cadets!
You can do it!

We don’t always have to output words to the screen using `cout`. We can also print variables of type `int`, `double`, and `float` and control the number of digits that appear after the decimal point. For example, if we had a variable that contained the value 3.14159265 we might only care about the first two numbers after the decimal point and just want to output 3.14 to the screen. We do that with the `precision()` member function. This function call will result in subsequent `float` or `double` variables being printed with the specified number of decimal places. In the following code, the number of digits is set to 2:

```cpp
#include <iostream>
using namespace std;
int main()
{
    double num = 3.14159265;
    cout.precision(2);
    cout << num << endl;
}
```

This code prints:

3.14

To display data in a similar way as a spreadsheet, we can create a field of characters and set the number of characters in each field using the `width()` and `fill()` member functions. Notice the use of the `left` flag in the following code, which positions the output on the left side of the field; the default is for the output to be on the right side:

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Norwich" << endl;
    cout.width(15);
    cout << "University" << endl;
    cout.fill('*');
    cout.width(20);
    cout << left << "Corps of Cadets" << endl;
}
```

The above code prints:

Norwich
    University
Corps of Cadets*****

### 5.1 Review Questions

- 1. Which of the following is a correct way to output Hello World to the screen?

  (a) output: "Hello World";
  (b) cout >> "Hello World";
  (c) cout << "Hello World";
  (d) console.output << "Hello World";

- 2. Which of the following is a correct way to output Hello! to the screen on one line and Goodbye! to the screen on the next line?

  (a) cout >> "Hello!" >> "Goodbye!";
  (b) output: "Hello!\nGoodbye!";
  (c) cout << "Hello!" << \n << "Goodbye!";
  (d) cout << "Hello!" << '\n' << "Goodbye!";

- 3. Aside from the answer in the previous question, write two alternative ways of printing Hello! and Goodbye! to the screen on two different lines.

- 4. Write several lines of code using the `width()` and `fill()` functions in a `main()` that prints Programming! to the screen with 4 'x' characters printed after it.

- 5. Write code to output the values 124, 12.376, z, 1000000, and strings! as distinct values, separated by spaces.

- 6. What is the output of the following program?

  ```cpp
  #include <iostream>
  #include <string>
  using namespace std;
  int main()
  {
      string shirt = "maroon", pants = "blue";

      cout << shirt << " " << pants << endl;
      return 0;
  }
  ```

### 5.2 Review Answers

- 1. c.

- 2. d.

- 3. `cout << "Hello!" << endl << "Goodbye!";` or `cout << "Hello!\nGoodbye!";`

  (OTHER SIMILAR ANSWERS ARE POSSIBLE)

- 4. `cout.fill('x');`

  `cout.width(16);`

  `cout << left << "Programming!";`

- 5. `cout << 124 << " " << 12.376 << " z" << 1000000 << " strings!";`

- 6. maroon blue

### 5.3 Further Reading

- http://java-samples.com/showtutorial.php?tutorialid=245
- http://www.cplusplus.com/doc/tutorial/basic_io
- http://www.cplusplus.com/reference/ostream/ostream/
- http://www.cplusplus.com/doc/tutorial/functions/

## Chapter 6

### Input

When a programmer wants a user to enter data, such as the price of an item, he or she will use the **cin** object, pronounced "see-in", in conjunction with `>>`, the **extraction operator** in the program. Let us look at the following code:

```cpp
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    cout << "Please enter a value for x: " << endl;
    cin >> x;
    return 0;
}
```

When you compile and run this code, here's what the output will look like:

Please enter a value for x:

As a user you may want to check the value that was entered. To do this, simply
