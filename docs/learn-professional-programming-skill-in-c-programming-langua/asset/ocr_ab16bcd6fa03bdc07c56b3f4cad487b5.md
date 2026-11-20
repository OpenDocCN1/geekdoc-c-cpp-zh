# Program # 4

| A C++ program without the #define preprocessor directive. | A C++ program using the #define preprocessor directive. |
|---|---|
| #include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x, y, z, result;
x = 2;
y = 3;
z = 5;
result = x + ((y * z) / 2);
cout<<result<<"\n";
result = x + ((y * z) / 2) + 10;
cout<<result<<"\n";
result = x + ((y * z) / 2) - 10;
cout<<result<<"\n";
result = x + ((y * z) / 2) / 2;
cout<<result;
getch();
return 0;
} |
| #include<iostream>
#include<conio.h>
#define R x + ((y * z) / 2)
using namespace std;
int main()
{
int x, y, z, result;
x = 2;
y = 3;
z = 5;
result = R;
cout<<result<<"\n";
result = R + 10;
cout<<result<<"\n";
result = R - 10;
cout<<result<<"\n";
result = R / 2;
cout<<result;
getch();
return 0;
} |
| This program is very complex due to the repetition of x + ((y * z) / 2). | This program is a simple and understandable due to the reduction of the expression x + ((y * z) / 2). |

# Macros

The Macros are another feature of the #define preprocessor directive that take arguments or parameters from the user like functions, process the inputs parameters and then return the result. When we pass parameters to a macro then the parameters are processed and the answer is returned back to the calling point. A macro can be