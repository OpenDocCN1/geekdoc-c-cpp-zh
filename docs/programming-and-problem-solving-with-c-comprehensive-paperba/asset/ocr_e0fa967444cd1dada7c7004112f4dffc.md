```
//********************************************************
// This program shows the placement
// of declarations and assignment operations
//********************************************************
#include <string>
using namespace std;
int main()
{
   const string firstPart = "Programming and Problem "
      const string secondPart = "Solving with C++"
      string bookTitle;
      string newEdition;
      bookTitle = firstPart + secondPart;
      newEdition = bookTitle + ", 6th Edition";
}
```

# Output

Have you ever asked someone, "Do you know what time it is?" only to have the person smile smugly, say, "Yes, I do," and walk away? This situation is like the one that currently exists between you and the computer. You now know enough C++ syntax to tell the computer to assign values to variables and to concatenate strings, but the computer won't give you the results until you tell it to write them out.

In C++, we write out the values of variables and expressions by using a special variable named cout (pronounced "see-out") along with the insertion operator (<<):
cout << "Hello";

This statement displays the characters Hello on the standard output device, usually the display screen.

The variable cout is predefined in C++ systems to denote an output stream. You can think of an output stream variable as a doorway through which we send a sequence of characters to an output device.

The insertion operator << (often pronounced as "to put") takes two operands. Its left-hand operand is a stream expression (in the simplest case, just a stream variable such as cout). Its right-hand operand is an expression, as in the following two examples:
cout << "The title is ";
cout << bookTitle + ", 6th Edition";

The insertion operator converts its right-hand operand to a sequence of characters and sends them to the output device through the stream variable. Notice how the << operator points in the direction the data is going—from the expression written on the right to the output stream on the left.

You can use the << operator several times in a single output statement. Each occurrence appends the next data item to the output stream. For example, we can write the preceding two output statements as
cout << "The title is " << bookTitle + ", 6th Edition";

If bookTitle contains "American History", both versions produce the same output:
The title is American History, 6th Edition