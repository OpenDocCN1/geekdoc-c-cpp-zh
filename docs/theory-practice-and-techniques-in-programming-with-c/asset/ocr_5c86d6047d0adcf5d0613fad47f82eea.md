is unique with unique names. Functions are called to carry out specific operations and they should be called strictly with the same number of parameters of the given type and in the same sequence. Suppose we call a function to add two floating point numbers, then we have to call the function with two floating point numbers only as an argument. If by chance, they are called with two integers or two characters, it can lead to error(s). But in OOP we can define multiple functions with the same name but with different types of arguments. We can have a function ‘add’ with two floating point numbers as arguments, another function ‘add’ with three integers, and a third function ‘add’ with four doubles, all in the same program. When we call function ‘add’ with four doubles, then the function with four doubles will be called and similarly if we call ‘add’ with three integers then the corresponding function will be called. This concept is also known as Function or Method overloading.
Let us look at an example to illustrate this concept.

# **Program 3.4**

```
```
//To demonstrate function overloading

// with three objects
#include<iostream>

using namespace std;

class MethO1 {P

public:
void add(int a, int b, int c){
cout<<"Sum = "<<(a+b+c)<<"\n";
}

void add(float a, float b){
cout<<"Sum = "<<(a+b)<<"\n";
}

void add(double a, double b, double c, double d){
cout<<"Sum = "<<(a+b+c+d)<<"\n";
}
```
```