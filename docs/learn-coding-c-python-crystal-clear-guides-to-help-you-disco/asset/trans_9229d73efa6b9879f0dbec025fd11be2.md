

## C++ 数学

Programming is mathematical in nature and as you might expect, there’s plenty of built-in scope for some quite intense maths. C++ has a lot to offer someone who’s implementing mathematical models into their code. It can be extremely complex or relatively simple.

### C++ = MC²

The basic mathematical symbols apply in C++ as they do in most other programming languages. However, by using the C++ Math Library, you can also calculate square roots, powers, trig and more.

### 步骤 1

C++'s mathematical operations follow the same patterns as those taught in school, in that multiplication and division take precedence over addition and subtraction. You can alter that though. For now, create a new file and enter:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float numbers = 100;

    numbers = numbers + 10; // This adds 10 to the initial 100

    cout << numbers << "\n";

    numbers = numbers - 10; // This subtracts 10 from the new 110

    cout << numbers << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_117_0.png)

### 步骤 2

While simple, it does get the old maths muscle warmed up. Note that we used a float for the numbers variable. While you can happily use an integer, if you suddenly started to use decimals, you would need to change to a float or a double, depending on the accuracy needed. Run the code and see the results.

![](img/e4c13757d4e90165bf028d9da386af01_117_2.png)

### 步骤 3

Multiplication and division can be applied as such:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float numbers = 100;

    numbers = numbers * 10; // This multiplies 100 by 10

    cout << numbers << "\n";

    numbers = numbers / 10; // And this divides 1000 by 10

    cout << numbers << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_117_1.png)

### 步骤 4

Again, execute the simple code and see the results. While not particularly interesting, it’s a start into C++ maths. We used a float here, so you can play around with the code and multiply by decimal places, as well as divide, add and subtract.

![](img/e4c13757d4e90165bf028d9da386af01_117_3.png)

### 步骤 5

The interesting maths content comes when you call upon the C++ Math Library. Within this header are dozens of mathematical functions along with further operations. Everything from computing cosine to arc tangent with two parameters, to the value of PI. You can call the header with:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{

}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_0.png)

### 步骤 6

Start by getting the square root of a number:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
    float number = 134;

    cout << "The square root of " << number << " is: " << sqrt(number) << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_2.png)

### 步骤 7

Here we created a new float called number and used the sqrt(number) function to display the square root of 134, the value of the variable, number. Build and run the code, and your answer reads 11.5758.

![](img/e4c13757d4e90165bf028d9da386af01_118_4.png)

### 步骤 8

Calculating powers of numbers can be done with:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
    float number = 12;

    cout << number << " to the power of 2 is " <<
    pow(number, 2) << "\n";
    cout << number << " to the power of 3 is " <<
    pow(number, 3) << "\n";
    cout << number << " to the power of 0.8 is " <<
    pow(number, 0.8) << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_1.png)

### 步骤 9

Here we created a float called number with the value of 12, and the pow(variable, power) is where the calculation happens. Of course, you can calculate powers and square roots without using variables. For example, pow (12, 2) outputs the same value as the first cout line in the code.

![](img/e4c13757d4e90165bf028d9da386af01_118_3.png)

### 步骤 10

The value of Pi is also stored in the cmath header library. It can be called up with the M_PI function. Enter cout << M_PI; into the code and you get 3.14159; or you can use it to calculate:

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
    double area, radius = 1.5;

    area = M_PI * radius * radius;

    cout << area << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_118_5.png)

## C++ 输入/输出

![](img/e4c13757d4e90165bf028d9da386af01_119_0.png)

> "The best programs are written so that computing machines can perform them quickly, and so that human beings can understand them clearly."
> 
> – Donald E. Knuth
> (Computer scientist, mathematician and author)

There's a satisfying feeling when you program code that asks the user for input, then uses that input to produce something that the user can see. Even if it's simply asking for someone's name, and displaying a personal welcome message, it's a big leap forward.

User interaction, character literals, defining constants, and file input and output are all covered in the following pages. All of which will help you to better understand how a C++ program works.

- 120 User Interaction
- 122 Character Literals
- 124 Defining Constants
- 126 File Input/Output

![](img/e4c13757d4e90165bf028d9da386af01_120_0.png)

## 用户交互

There’s nothing quite as satisfying as creating a program that responds to you. This basic user interaction is one of the most taught aspects of any language and with it you’re able to do much more than simply greet the user by name.

![](img/e4c13757d4e90165bf028d9da386af01_121_0.png)

### 你好，DAVE

You have already used cout, the standard output stream, throughout our code. Now you’re going to be using cin, the standard input stream, to prompt a user response.

### 步骤 1

Anything that you want the user to input into the program needs to be stored somewhere in the system memory, so it can be retrieved and used. Therefore, any input must first be declared as a variable, so it’s ready to be used by the user. Start by creating a blank C++ file with headers.

![](img/e4c13757d4e90165bf028d9da386af01_121_1.png)

### 步骤 2

The data type of the variable must also match the type of input you want from the user. For example, to ask a user their age, you would use an integer like this:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    int age;
    cout << "what is your age: ";
    cin >> age;

    cout << "\nYou are " << age << " years old.\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_121_3.png)

### 步骤 3

The cin command works in the opposite way from the cout command. With the first cout line you’re outputting ‘What is your age’ to the screen, as indicated with the chevrons. Cin uses opposite facing chevrons, indicating an input. The input is put into the integer age and called up in the second cout command. Build and run the code.

![](img/e4c13757d4e90165bf028d9da386af01_121_2.png)

### 步骤 4

If you’re asking a question, you need to store the input as a string; to ask the user their name, you would use:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string name;
    cout << "what is your name: ";
    cin >> name;

    cout << "\nHello, " << name << ". I hope you're well today?\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_121_4.png)

### 步骤 5

The principal works the same as the previous code. The user’s input, their name, is stored in a string, because it contains multiple characters, and retrieved in the second cout line. As long as the variable ‘name’ doesn’t change, then you can recall it wherever you like in your code.

![](img/e4c13757d4e90165bf028d9da386af01_122_0.png)

### 步骤 6

You can chain input requests to the user but just make sure you have a valid variable to store the input to begin with. Let’s assume you want the user to enter two whole numbers:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    int num1, num2;

    cout << "Enter two whole numbers: ";
    cin >> num1 >> num2;

    cout << "you entered " << num1 << " and " <<
    num2 << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_1.png)

### 步骤 7

Likewise, inputted data can be manipulated once you have it stored in a variable. For instance, ask the user for two numbers and do some maths on them:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    float num1, num2;

    cout << "Enter two numbers: \n";
    cin >> num1 >> num2;

    cout << num1 << " + " << num2 << " is: " <<
    num1 + num2 << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_2.png)

### 步骤 8

While cin works well for most input tasks, it does have a limitation. Cin always considers spaces as a terminator, so it’s designed for just single words not multiple words. However, getline takes cin as the first argument and the variable as the second:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string mystr;
    cout << "Enter a sentence: \n";
    getline(cin, mystr);

    cout << "Your sentence is: " << mystr.size() <<
    " characters long.\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_3.png)

### 步骤 9

Build and execute the code, then enter a sentence with spaces. When you’re done the code reads the number of characters. If you remove the getline line and replace it with cin >> mystr and try again, the result displays the number of characters up to the first space.

![](img/e4c13757d4e90165bf028d9da386af01_122_4.png)

### 步骤 10

Getline is usually a command that new C++ programmers forget to include. The terminating white space is annoying when you can’t figure out why your code isn’t working. In short, it’s best to use getline(cin, variable) in future:

```cpp
#include <iostream>
using namespace std;

int main ()
{
    string name;
    cout << "Enter your full name: \n";
    getline(cin, name);

    cout << "\nHello, " << name << "\n";
}
```

![](img/e4c13757d4e90165bf028d9da386af01_122_5.png)

