
### Q19. What do you understand by recursive function?

Ans. To minimize the repetition of code in a function, you can write a function that calls itself. The situation in which a function calls itself is called recursion and that function is called a recursive function. This function is called repeatedly, unless the code included in the body of function terminates the chain of calls by implementing a condition within an if statement. You can use a recursive function with the if statement within the body of function.

### Q20. What is inline function?

Ans. Inline functions are those functions created with the inline keyword. The use of the inline function enables the compiler to copy the code from the function definition to the code of calling program, which prevents the program from creating a separate set of instructions in memory. This results in less overhead for the compiler and helps in faster execution of the program.

### Q21. Differentiate between private and public inheritance

Ans. In private inheritance, all the private members of a base class remain private in the base class, and all public and protected members of the base class become private members of the derived class. In public inheritance, all private members of a base class remain private in the base class, protected members remain protected in the derived class, and public members remain public in the derived class. Note that private members of a base class are never inherited to its derived classes.

## Debugging Exercises

### Q1. What will be the output of the following program?

```
#include<iostream.h>
int main()
{
int num1, num2, sum;
cout<<"Enter two numbers: "<< endl;
cin>>num1;
cin>>num2;
sum = num1 + num2;
cout<<"The sum of the two numbers is: "<<sum;
return 0;
}
```

Ans. The output of the preceding program is as follows:

```
Enter two numbers:
10
35
The sum of the two numbers is: 45
```

### Q2. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
bool a = false;
cout << "The value of the boolean type variable is: " <<a;
 return 0;
 }
```

Ans. The output of the preceding program is as follows:

The value of the boolean type variable is: 0

### Q3. What is the output of the following program?

```
#include <iostream.h>
#include <string.h>

class Person {
 char name[20];

public:
 void setName(char *n);
 void getName(char *n);
private:
 double wage;

public:
 void setwage(double w);
 double getwage();
 };

void Person::setName(char *n)
 {
 strcpy(name, n);
 }
void Person::getName(char *n)
 {
 strcpy(n, name);
 }
void Person::setwage(double w)
 {
 wage = w;
 }
double Person::getwage()
 {
 return wage;
 }

int main()
 {
 Person p;
 char name[20];
 p.setName("Kerry");
 p.setwage(75000);
 p.getName(name);
 cout << name << " makes $";
 cout << p.getwage() << " per year.";
 return 0;
 }
```

Ans. Output of the preceding program is as follows:

Kerry makes $75000 per year.

### Q4. What is the output of the following program?

```
#include <iostream.h>
class MyClass {
    char name;
public:
    MyClass(char c) {
        name = c;
        cout << "Constructor of MyClass";
        cout << name << endl;
    }
    ~MyClass() {
        cout << "Destructor of MyClass" << name << endl;
    }
};
MyClass myMethod()
{
    MyClass temp('B');
    return temp;
}
int main()
{
    MyClass ob('A');
    myMethod();
    return 0;
}
```

Ans. Output of the preceding program is as follows:

Constructor of MyClassA
Constructor of MyClassB
Destructor of MyClassB
Destructor of MyClassB

### Q5. What is the output of the following program?

```
#include <iostream.h>
#include <string.h>
class MyString {
    char *p;
    int len;
public:
    MyString(char *ptr);
    ~MyString();
    void show();
};
MyString::MyString(char *ptr)
{
    len = strlen(ptr);
    p = new char [len+1];
    strcpy(p, ptr);
}
MyString::~MyString()
{
    cout << "Releasing allocated memory\n";
    delete [] p;
}
void MyString::show()
{
    cout << p << " - length: " << len;
    cout << endl;
}
int main()
{
    MyString stringobject1("V_charu@newindia.com"),
    stringobject2("V_charu@indus.com");
    stringobject1.show();
    stringobject2.show();
    return 0;
 }
```

Ans. Output of the preceding program is as follows:

```
V_charu@newindia.com - length: 20
V_charu@indus.com - length: 17
Releasing allocated memory
Releasing allocated memory
```

### Q6. What is the output of the following program?

```
#include <iostream.h>
class ThisPtr
{
    int a, b;
    public:
    ThisPtr(int n, int m) {
        this->a = n;
        this->b = m;
    }
    int add() {
        return this->a + this->b;
    }
    void show();
};
void ThisPtr::show()
{
    int t;
    t = this->add();
    cout << t << endl;
}
int main()
{
    ThisPtr ob(10, 14);
    ob.show();
    return 0;
}
```

Ans. Output of the preceding program is as follows:

```
24
```

### Q7. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
 struct student
 {
 char standard;
 int roll_num;
 } ;
 student Johnny;
 Johnny.standard='8';
 Johnny.roll_num=22;
 cout << "The student is in " << Johnny.standard<<" standard."<<endl;
 cout << "The roll number of the student is " << Johnny.roll_num <<endl;
 return 0;
}
```

Ans. The output of the preceding program is as follows:

The student is in 8 standard.
The roll number of the student is 22

### Q8. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
 union example
 {
 double num;
 double num2;
 } ;
 example numbers;
 numbers.num=10.2665;
 cout << "The value of the numbers.num is: " << numbers.num << endl;
 cout << "The value of the numbers.num2 is: " << numbers.num2 << endl;
 return 0;
}
```

Ans. The output of the preceding program is as follows:

The value of the numbers.num is: 10.2665
The value of the numbers.num2 is: 10.2665

### Q9. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
 int x = 10, y = 3, sum, sub, mul;
 sum = x + y;
 sub = x - y;
 mul = x * y;
 cout << "Addition of " << x << " and " << y << " is : " << sum << endl;
 cout << "Subtraction of " << x << " and " << y << " is : " << sub << endl;
 cout << "Multiplication of " << x << " and " << y << " is : " << mul << endl;
 return 0;
}
```

Ans. The output of the preceding program is as follows:

```
Addition of 10 and 3 is : 13
Subtraction of 10 and 3 is : 7
Multiplication of 10 and 3 is : 30
```

### Q10. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
int a=10;
int *b;
int *c;
b=&a;
c=&b;
cout<<a<<"\t"<<*b<<c<<"\n";
cout<<&a<<c<<"\t"<<*c<<b<<"\n";
cout<<&b<<&c<<"\t"<<c;
return 0;
}
```

Ans. Output of the preceding program is as follows:

```
10 10
0x0012ff68 0x0012ff68
0x0012ff64 0x0012ff64
```

### Q11. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
char name [] = "kogent Solutions";
char *getchar;
getchar = name;
for (int i=0; name[i] != '\0'; i++)
{
cout<<*getchar<< " ";
getchar++;
}
return 0;
}
```

Ans. Output of the preceding program is as follows:

k o g e n t   S o l u t i o n s

### Q12. What will be the output of the following program?

```
#include<iostream.h>
#include <math.h>
int main()
{
int fvalue, svalue;
int * ptr;
ptr = &fvalue;
*ptr = 10;
ptr = &svalue;
*ptr = 20;
cout << "Firstvalue is " << fvalue << endl;
cout << "Secondvalue is " << svalue << endl;
return 0;
}
```

Ans. Output of the preceding program is as follows:

Firstvalue is 10
Secondvalue is 20

### Q13. What will be the output of the following program?

```
#include <iostream.h>
#include <math.h>
int main()
{
float num1=56.55, num2=23.25, num3=35.66 ;
float num;
num =(num1, num2, num3, num1+num2+num3);
cout << num << endl;
return 0;
}
```

Ans. The output of the preceding program is as follows:

115.459999

### Q14. What will be the output of the following program?

```
#include <iostream.h>
int i = 5;
int main ( )
{
int j=++i;
cout << "Value of variable j is " << j << endl;
cout << "Value of variable i is " << i << endl;
return 0;
}
```
