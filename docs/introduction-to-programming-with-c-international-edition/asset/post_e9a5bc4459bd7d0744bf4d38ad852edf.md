
cin >> radius;
// Step 2: Compute area
double area = radius * radius * 3.14159;
// Step 3: Display the area
cout << "The area is " << area << endl;
return 0;
```

![](img/a3e51f581794c1a71fc8822a36605679_57_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_57_1.png)

Line 8 displays a string "Enter a radius: " to the console. This is known as a prompt because it directs the user to input something. Your program should always tell the user what to enter when expecting input from the keyboard.

Line 9 uses the cin object to read a value from the keyboard.

![](img/a3e51f581794c1a71fc8822a36605679_57_2.png)

Note that cin (pronounced see-in) stands for console input. The >> symbol, referred to as the stream extraction operator, assigns an input to a variable. As shown in the sample run, the program displays the prompting message "Enter a radius: ", the user then enters number 2, which is assigned to variable radius. The cin object causes a program to wait until data is entered at the keyboard and the Enter key is pressed. C++ automatically converts the data read from the keyboard to the data type of the variable.

> The >> operator is the opposite of the << operator. The >> indicates that the data flows from cin to a variable. The << shows that the data flows from a variable or a string to cout. You can think of the stream extraction operator >> as an arrow that points to the variable and the stream insertion operator << as an arrow that points to the cout, as shown here:

```
cin >> variable; // cin -> variable;
cout << "Welcome "; // cout <- "Welcome";
```

multiple input

You can use a single statement to read multiple input. For example, the following statement reads three values into variable x1, x2, and x3:

![](img/a3e51f581794c1a71fc8822a36605679_58_0.png)

### Listing 2.3 ComputeAverage.cpp

```
#include <iostream>
using namespace std;

int main()
{
// Prompt the user to enter three numbers
double number1, number2, number3;
cout << "Enter three numbers: ";
cin >> number1 >> number2 >> number3;

// Compute average
double average = (number1 + number2 + number3) / 3;

// Display result
cout << "The average of " << number1 << " " << number2
<< " and " << number3 << " is " << average << endl;

return 0;
}
```

reading three numbers

![](img/a3e51f581794c1a71fc8822a36605679_58_1.png)

enter input in one line

![](img/a3e51f581794c1a71fc8822a36605679_58_2.png)

enter input in multiple lines

Line 8 prompts the user to enter three numbers. The numbers are read in line 9. You may enter eight numbers separated by spaces, then press the Enter key, or enter each number followed by the Enter key, as shown in the sample run of this program.

> **Note** Most of the programs in the early chapters of this book perform three steps: input, process, and output, called IPO. Input is receiving input from the user, process is producing results using the input; and output is displaying the results.

## 2.2 How do you write the statements to let the user enter an integer and a double value from the keyboard?

## 2.3 What is the printout if you entered 2 2.5 when executing the following code?

```
double width;
double height;
cin >> width >> height;
cout << width * height;
```

## 2.4 Identifiers

Identifiers are the names that identify elements such as variables and functions in a program.

As you see in Listing 2.3, main, number1, number2, number3, and so on are the names of things that appear in the program. In programming terminology, such names are called identifiers. All identifiers must obey the following rules:

- An identifier is a sequence of characters comprising letters, digits, and underscores (_).
- An identifier must start with a letter or an underscore; it cannot start with a digit.
- An identifier cannot be a reserved word. (See Appendix A, “C++ Keywords,” for a list of reserved words.)
- An identifier can be of any length, but your C++ compiler may impose restriction. Use identifiers of 31 characters or fewer to ensure portability.

For example, area and radius are legal identifiers, whereas 2A and d+4 are illegal identifiers because they do not follow the rules. The compiler detects illegal identifiers and reports syntax errors.

**Note** Since C++ is case-sensitive. area, Area, and AREA are all different identifiers.

**Tip** Identifiers are used to name variables, functions, and other things in a program. Descriptive identifiers make programs easy to read. Avoid using abbreviations for identifiers—using complete identifiers is more descriptive. For example, numberOfStudents is better than numStuds, numOfStuds, or numofStudents. We use descriptive names for computeSquare in the text. However, for brevity occasionally we use variables names such as i, j, k, x, and y in the code snippets. These names also provide a generic tone to the code snippets.

### 2.4 Which of the following identifiers are valid? Which are C++ keywords?

- miles, Test, a++, --a, 4#R, $4, #44, apps
- main, double, int, x, y, radius

## 2.5 Variables

Variables are used to represent values that may be changed in the program.

As you see from the programs in the preceding sections, variables are used to store values to be used later in a program. They are called variables because their values can be changed.

why called variables?

In the program in Listing 2.2, `radius` and `area` are variables of the double-precision, floating-point type. You can assign any numerical value to `radius` and `area`, and the values of `radius` and `area` can be reassigned. For example, in the following code, `radius` is initially 1.0 (line 2) and then changed to 2.0 (line 7), and area is set to 3.14159 (line 3) and then reset to 12.56636 (line 8).

```
1 // Compute the first area
2 radius = 1.0; // radius: 1.0
3 area = radius * radius * 3.14159; // area: 3.14159
4 cout << "The area is " << area << " for radius " << radius;
5
6 // Compute the second area
7 radius = 2.0; // radius: 2.0
8 area = radius * radius * 3.14159; // area: 12.56636
9 cout << "The area is " << area << " for radius " << radius;
```

Variables are used to represent data of a certain type. To use a variable, you declare it by telling the compiler its name as well as the type of data it can store. The variable declaration tells the compiler to allocate appropriate memory space for the variable based on its data type. The syntax for declaring a variable is

```
datatype variableName;
```

Here are some examples of variable declarations:

```
int count; // Declare count to be an integer variable
double radius; // Declare radius to be a double variable
double interestRate; // Declare interestRate to be a double variable
```

These examples use the data types int and double. Later you will be introduced to additional data types, such as short, long, float, char, and bool.

If variables are of the same type, they can be declared together, as follows:

```
datatype variable1, variable2, ..., variablen;
```

The variables are separated by commas. For example,

```
int i, j, k; // Declare i, j, and k as int variables
```

> **Note** We say “declare a variable,” but not “define a variable.” We are making a subtle distinction here. A definition defines what the defined item is, but a declaration usually involves allocating memory to store data for the declared item.

> **Note** By convention, variable names are in lowercase. If a name consists of several words, concatenate all of them and capitalize the first letter of each word except the first. Examples of variables are `radius` and `interestRate`.

Variables often have initial values. You can declare a variable and initialize it in one step. Consider, for instance, the following code:

```
int count = 1;
```

This is equivalent to the next two statements:

```
int count;
count = 1;
```

You can also use shorthand to declare and initialize variables of the same type together. For example,

```
int i = 1, j = 2;
```

**Note** C++ allows an alternative syntax for declaring and initializing variables, as shown in the following example:

```
int i(1), j(2);
```

which is equivalent to

```
int i = 1, j = 2;
```

**Tip** A variable must be declared before it can be assigned a value. A variable declared in a function must be assigned a value. Otherwise, the variable is called uninitialized and its value is unpredictable. Whenever possible, declare a variable and assign its initial value in one step. This will make the program easy to read and will avoid programming errors.

Every variable has a scope. The scope of a variable is the part of the program where the variable can be referenced. The rules that define the scope of a variable will be introduced gradually later in the book. For now, it's sufficient to know that a variable must be declared and initialized before it can be used.

### 2.5 Identify and fix the errors in the following code:

```
#include <iostream>
using namespace std;

int Main()
{
    int i = k + 1;
    cout << i << endl;
}

int i = 1;
cout << i << endl;

}
```

## 2.6 Assignment Statements and Assignment Expressions

An assignment statement designates a value for a variable. An assignment statement can be used as an expression in C++.
