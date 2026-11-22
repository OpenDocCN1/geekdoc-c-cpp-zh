+   1. int sum (int);
+   float sum(float);
+   double sum(double);

Here, we have declared three functions with the same name sum. Each function takes just one parameter but all are of different types. That is number of parameters in all overloaded function sum is same but type of parameter is different.

+   2. void show(int,int);
+   Void show(int);
+   Void show(int,int,int);

Here number of parameters a re not same in show functions but type is same.

+   3. void show(int,char);
+   void show (char, float);
+   void show(int);
+   int show(int,int);
+   float show(char,char,char);

Here we have a mix of overloaded show functions. Some have same number of arguments but type is different and some have same type of argument but numbers of argument are different.

When we have number of overloaded functions in a program, which function to call is determined by either checking type of argument or number of argument. Note return type does not play any role in function overloading as which function to call is determined by checking type and number of argument a function accepts. When control is transferred to function and function is about to return after execution then return type comes to play.

In function overloading compiler first tries to find an exact match. If exact match is not then integral promotion/ demotion is used. User defined conversion methods may be used also in case a class object is to be converted to any built-in type or vice-versa.

```
/*PROG 5.24 DEMO OF FUNCTION OVERLOADING VER 1*/
#include < iostream.h >
#include < conio.h >
void main( )
{
void show(int);
void show(float);
void show(char);
void show(char*);

int x =10;
float y= 23.45;
char ch= 'p';
```