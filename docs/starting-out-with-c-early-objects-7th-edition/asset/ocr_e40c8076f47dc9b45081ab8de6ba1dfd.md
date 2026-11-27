```
char letter;
cout << "The ASCII value of uppercase letters"
<< " are:" << endl;
cout << static_cast<int>('A') << " "
<< static_cast<int>('Z') << endl;
cout << "The ASCII value of lowercase letters"
<< " are:" << endl;
cout << static_cast<int>('a') << " " << endl;
cout << static_cast<int>('z') << endl;
cout << "Enter a letter and I will tell you its"
ASCII code.";
cin >> letter;
cout << "The ASCII code for " << letter << " is"
<< static_cast<int>(letter) << endl;
return 0;
}
```

# 3.16 What will the following program display?

```
#include <iostream>
using namespace std;
int main()
{
int integer1 = 10;
int integer2 = 2;
double result;
result = integer1 / integer2;
cout << "result = " << result << endl;
result = static_cast<double>(integer1)/
integer2;
cout << "result = " << result << endl;
return 0;
}
```

# 3.6 Named Constants

CONCEPT: Constants may be given names that symbolically represent them in a program.

In Chapter 2, you learned about numbers and strings being expressed as constants. For example, the following statement contains the numeric constant 6.129: