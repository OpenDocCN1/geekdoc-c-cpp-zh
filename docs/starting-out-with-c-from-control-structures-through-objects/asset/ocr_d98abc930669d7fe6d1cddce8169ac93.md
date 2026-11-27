# Program 2-29

```
#include <iostream>
using namespace std;int main(){double shares=220.0;
double avgPrice=14.67;cout<<"There were "<<shares
<<" shares sold at $"<<avgPrice<<" per share.\n";
return 0;}
```

# Program Output

There were 220 shares sold at $14.67 per share.

Although the program is syntactically correct (it doesn’t violate any rules of C++), it is very difficult to read. The same program is shown in Program 2-30, written in a more reasonable style.

# Program 2-30

```
// This example is much more readable than Program 2-29.
// #include <iostream>
using namespace std;
int main()
{
	double shares = 220.0;
	double avgPrice = 14.67;
	cout << "There were " << shares << " shares sold at $";
	cout << avgPrice << " per share.\n";
	return 0;
}
```

# Program Output

There were 220 shares sold at $14.67 per share.

Programming style refers to the way source code is visually arranged. Ideally, it is a consistent method of putting spaces and indentions in a program so visual cues are created. These cues quickly tell a programmer important information about a program.

For example, notice in Program 2-30 that inside the function main’s braces each line is indented. It is a common C++ style to indent all the lines inside a set of braces. You will also notice the blank line between the variable definitions and the cout statements. This is intended to visually separate the definitions from the executable statements.

NOTE: Although you are free to develop your own style, you should adhere to common programming practices. By doing so, you will write programs that visually make sense to other programmers.

Another aspect of programming style is how to handle statements that are too long to fit on one line. Because C++ is a free-flowing language, it is usually possible to spread a statement over several lines. For example, here is a cout statement that uses five lines: