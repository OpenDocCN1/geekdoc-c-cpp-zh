# Hi there

The identifier **endl** (meaning “end line”) is a special C++ feature called a _manipulator_. We discuss manipulators in detail in Chapter 3. For now, the important thing to note is that **endl** lets you finish an output line and go on to the next line whenever you wish.

Here is a program that contains declarations, assignment statements, and output statements.

```
// Example program containing declarations,
// string assignment statements, and output
// statements
//********************************************************************
#include <iostream> // For cout, endl
#include <string>
using namespace std;
int main ()
{
    const string BORDER = "********************************************************************";
    const string NAME = "Susy Sunshine";
    const string MESSAGE = "Good Morning";
    string outMessage;
    cout << BORDER << endl;
    outMessage = MESSAGE + " to " + "Miss " + NAME;
    cout << outMessage << "!" << endl;
    cout << BORDER << endl;
    return 0;
}
```

```
********************************************************************
Good Morning to Miss Susy Sunshine!
********************************************************************
```

# Beyond Minimalism: Adding Comments to a Program

All you need to create a working program is the correct combination of declarations and executable statements. The compiler ignores comments, but they are of enormous help to anyone who must read the program. Comments can appear anywhere in a program except in the middle of an identifier, a reserved word, or a literal constant.

C++ comments come in two forms. The first is any sequence of characters