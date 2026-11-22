declared within a function remain local to that function. Additionally, variables declared within curly braces within any function are local to that block inside that function.

In the program in Figure 6-10, note that the variable b comes into existence when it is declared but ceases to exist when the program ends. The variable c has a much shorter life; it is only “alive” between the interior, nested braces. In other words, it is in scope between the braces. Programmers would also say that c is accessible only within the braces. After the brace that ends the block in which a variable was declared, the variable is out of scope; in other words, it is inaccessible.

```
#include<iostream>
using namespace std;
int main()
{
   int b = 2;
   cout << b;
   {
      int c = 3;
      cout << c;
   }
   cout << b;
   return 0;
}
```

b comes into existence
c comes into existence
c goes out of scope; you can't use c anymore
b goes out of scope; you can't use b anymore

Figure 6-10 Demonstrating scope

No variable can be accessed outside its scope – that is, beyond the block in which it is declared. You wouldn’t try to use a variable before it is declared; similarly, you can’t use it after it goes out of scope. Figure 6-11 shows a program that does not compile because it contains several attempts to access a variable outside its scope. Make sure you understand each note in the figure. The figure also shows the use of a global variable named a. Because a is declared outside the main( ) function, a is accessible in any function in the file.

> The program shown in Figure 6-11 demonstrates that you can declare variables prior to or anywhere within a function, but the program does not demonstrate the most preferred technique for declaring variables. C++ programmers usually declare most of their variables at the beginning of the function definition. (You will see why in Chapter 7.) A program will compile and run correctly even if its variables and their types at the beginning of the function’s code. A program will compile and run if the variable declarations are scattered throughout the functions, but if the variables are declared in the same place, it is easier to find them and to change their initial values later, if necessary. If you use variables, you place the variables together, you can more easily see whether you use them inadvertently giving two variables the same name.

> Technically, the scope of a variable is the environment in which it is known or visible. The lifetime of a variable is the time during which it is defined—from declaration to destruction. Frequently, these periods are the same and the terms are used interchangeably.