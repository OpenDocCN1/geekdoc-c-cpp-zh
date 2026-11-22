value is sent back to the main() function, where it is assigned to the usersInitial variable. Then, the returned value is displayed.

The function askUserForInitial() declares a local variable named letter. At the prompt, the user types a character, which is stored in letter. The variable letter is local to the function, it goes out of existence when the function ends. Before the function ends, however, a copy of the contents of letter is returned to the main() function, where it is assigned to another variable, usersInitial. In main() the askUserForInitial() function's value is a character; for example, when the program was executed in Figure 6-16, its value was 'J'.

TIP The statement return letter; in Figure 6-15 can be alternatively written with parentheses as return(letter); Both statements work identically.

TIP Sometimes you can use a function value directly without assigning it to a variable. For example, you might use a numeric function's value in an arithmetic statement. If getAge() is a function that returns an integer, then you can write a subsequent statement such as the following: int nextYear = getAge() + 1;

It is perfectly legal to call a function that returns a value and then not use the value. For example, the main() function in Figure 6-7 calls askUserForInitial(), but neither displays its return value nor assigns it to any variable. When the main() function calls askUserForInitial(), the prompt appears and the user can enter a character. However, when the program displays its output, usersInitial does not contain the character input by the user; instead, usersInitial contains whatever values were stored in that location by chance when the variable was declared. The programmer surely meant to yet did not assign the return value of askUserForInitial() to the usersInitial variable prior to displaying. There might be other occasions in which you want to execute the statements in a function but are unconcerned with the return value. In those cases, you are free to not use the value.

```
#include<iostream>
using namespace std;
int main()
{
   char usersInitial;
   char askUserForInitial();
   askUserForInitial();
   cout << "Your initial is " << usersInitial << endl;
   // displays garbage
   return 0;
}
```

Figure 6-7 A legal but pointless use of askUserForInitial()

Just as any variable in a C++ program can have only one data type; each function in a C++ program can have only a single type (which is its return type), and each time a function executes,