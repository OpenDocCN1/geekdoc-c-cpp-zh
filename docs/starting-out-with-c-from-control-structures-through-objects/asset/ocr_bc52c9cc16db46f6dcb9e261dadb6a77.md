nonblank character and starts reading, it stops reading when it gets to the next whitespace character. Program 3-18 illustrates this problem.

# Program 3-18

```
// This program illustrates a problem that can occur if
// cin is used to read character data into a string object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name;
   string city;

   cout << "Please enter your name: ";
   cin >> name;
   cout << "Enter the city you live in: ";
   cin >> city;

   cout << "Hello, " << name << endl;
   cout << "You live in " << city << endl;
   return 0;
}
```

# Program Output with Example Input Shown in Bold

> Please enter your name: Kate Smith [Enter]
> Enter the city you live in: Hello, Kate
> You live in Smith

Notice that the user was never given the opportunity to enter the city. In the first input statement, when cin came to the space between Kate and Smith, it stopped reading, storing just Kate as the value of name. In the second input statement, cin used the leftover characters it found in the keyboard buffer and stored Smith as the value of city.

To work around this problem, you can use a C++ function named getline. The getline function reads an entire line, including leading and embedded spaces, and stores it in a string object. The getline function looks like the following, where cin is the input stream we are reading from and inputLine is the name of the string object receiving the input.

```
getline(cin, inputLine);
```

Program 3-19 illustrates using the getline function.

# Program 3-19

```
// This program demonstrates using the getline function
// to read character data into a string object.
#include <iostream>
#include <string>
using namespace std;
```