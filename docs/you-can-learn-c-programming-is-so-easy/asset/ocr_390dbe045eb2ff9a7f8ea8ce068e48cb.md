# The C++
Language
Tutorial

```
// null-terminated sequences of
characters
#include <iostream>
using namespace std;
int main ()
{
char question[] = "Please, enter your
first
name: ";
char greeting[] = "Hello, ";
char yourname [80];
cout << question;
cin >> yourname;
cout << greeting << yourname << "!";
return 0;
}
```

Please, enter your first name:
John
Hello, John!

As you can see, we have declared three arrays of char elements. The first two
were initialized with string literal
constants, while the third one was left uninitialized. In any case, we have to
specify the size of the array: in the
first two (question and greeting) the size was implicitly defined by the length of
the literal constant they were
initialized to. While for yourname we have explicitly specified that it has a size
of 80 chars.

Finally, sequences of characters stored in char arrays can easily be converted
into string objects just by using the
assignment operator: