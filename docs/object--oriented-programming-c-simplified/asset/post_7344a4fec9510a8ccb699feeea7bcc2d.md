
## CHAPTER 13 TEMPLATE PROGRAMMING

### 13.1 INTRODUCTION

Template is one of the most important and useful feature of C++ which was added only a few years back. Template provides the idea of generic classes. Use of one function or class that works for all data types is generalization. With the help of templates and functions we can create generic data types and idea leads to generic programming. In the generic programming generic data types are passed as argument to function and classes.

- Template provides the idea of generic classes.
- Use of one function or class that works for all data types is generalization.
- With the help of templates and functions we can create generic data types and this idea leads to generic programming.
- In the generic programming generic data types are passed as argument to function and classes.
- A template is similar to a macro which can work for different types of data.
- A template created for a function so a function works for variety of data types is termed as function template.
- For example a function template max is written which finds maximum of two integer, two floats, two chars etc.
- Similarly, when a template is written for a class so one single class works for variety of data types is termed as class template.

### 13.2 FUNCTION TEMPLATE

- A function template is created when we write one definition of function which works with different type of data types.
- A function template does not occupy space in memory.
- The actual definition of function template is generated when function is called with specific data type.
- The function template does not result in saving memory.
- Function template simply relieves us from writing same amount of code for different data types.
- The syntax for creating a function template :

```
template <class name>
function definition;
```

Before function definition we write template which is a keyword. In the brackets < and > we write class and any name which serves as the generic type. The name may be a single character or a word (similar to identifier). The name usually written in capital but may be in small case too.

We present below a small example of function template.

```cpp
/*PROG 13.1 DISPLAYING DIFFERENT TYPES OF VARIABLES WITH THEIR TYPE USING FUNCTION TEMPLATE */
#include <iostream.h>
#include <typeinfo.h>
template <class FUNC>
void show(FUNC par)
{
cout << "Displaying" << typeid(par).name() << "Parameter" << par << endl;
}
void main( )
{
int x = 234;
float y = 34.56f;
double d = 3.444456;
char ch = 'P';
char *s = "Template";
show(x);
show(y);
show(d);
show(ch);
show(s);
}
```

OUTPUT :
Displaying int Parameter 234
Displaying float Parameter 34.56
Displaying double Parameter 3.44446
Displaying char Parameter P
Displaying char * Parameter Template

### EXPLANATION

The function template is written as :

```cpp
void show(FUNC par)
{
    cout << "Displaying" << typeid(par).name() << "<Parameter>" << par
         << endl;
}
```

The line template<class FUNC> has to be written whenever you want to create either a function template or class template. The name FUNC is generic data type name. It is replaced by the actual data type when a specific data type is used with the function call. The statement typeid(par).name gives the actual data type of the variable as discussed earlier. In the main when the following functions are called, depending upon type of parameter is passed, a separate function definition is generated in the memory.

```cpp
show(x);
show(y);
show(d);
show(ch);
show(s);
```

For example, for show(x) as type of x is int, function definition is generated as (because of function template void show( )FUNC par) :

```cpp
void show(FUNC par)
{
    cout << "Displaying" << typeid(par).name() << "<Parameter>" << par
         << endl;
}
```

Similarly for other data types function definition will be generated. That is for 5 different data types with function template show five different versions of show are generated in the memory. So function template does not save memory. It saves us only from writing repetitive code which works for different type of data.

```cpp
/* PROG 13.2 TO FIND MAXIMUM OF TWO NUMBER USING FUNCTION TEMPLATE */
#include <iostream.h>
#include <conio.h>
template < class FUNC >
FUNC max2(FUNC a, FUNC b)
{
 return (a>b? a :b);
}
void main( )
{
 int x=10,y=20;
 float f1=2.4, f2=4.5;
 char ch1='A', ch2='B';
 clrscr( );
 cout << "\n Max of two integers " << x << " & " << y
      << " is" << endl;
 cout << max2(x,y);
 cout << "\n Max of two floats " << f1 << " & " << f2
      << " is" << endl;
 cout << max2(f1,f2);
 cout << "\n Max of two chars " << ch1 << " & " << ch2
      << " is" << endl;
 cout << max2(ch1,ch2);
 getch( );
}
```

OUTPUT :
Max of two integers 10 & 20 is 20
Max of two floats 2.4 & 4.5 is 4.5
Max of two chars A & B is B

### EXPLANATION

In the program we have written a function template which finds maximum of different data types passed as argument by returning it from the function template. The function template is written as :

```cpp
template < class FUNC >
FUNC max2(FUNC a, FUNC b)
{
 return (a>b ? a :b);
}
```

Here only one generic data type is used but thrice, two times as argument to the function template max2, and third time as return type for the function template max2.

In the main again as function calls are encountered in the main as max2(x,y), max2(f1,f2), and max2(ch1,ch2). Three different functions from the function template definition are generated and all instances of generic types are replaced by int, float and char respectively in separate function definition.

This is as shown below :

```cpp
int max2(int a, int b)
{
    return (a>b ? a :b);
}
float max2(float a, float b)
{
    return (a>b ? a :b);
}
char max2(char a, char b)
{
    return (a>b ? a :b);
}
```

```cpp
/* PROG 13.3 SORTING ARRAY ELEMENTS USING FUNCTION TEMPLATE VER 1*/
#include <iostream.h>
#define S 5
template<class TYPE>
void sort(TYPE arr[])
{
    int i,j;
    for(i=0;i<S;i++ )
    for(j=i+1;j<S;j++ )
    if(arr[i]>arr[j])
    {
        TYPE t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }
    for(i=0;i<S;i++ )
    cout << arr[i] << " ";
    cout << endl;
}
```

```cpp
void main( )
{
    int arr[S]={1, 34, 56,22, 15};
    float far[S]={2.3, 1.5, 4.8, 1.3, 5.8};
    char carr[S]={'a','c','e','b','d'};
    cout << "SORTED INTEGER ARRAY" << endl;
    sort(arr);
    cout << "SORTED FLOAT ARRAY" << endl;
    sort(far);
    cout << "SORTED CHAR ARRAY" << endl;
    sort(carr);
}
```
OUTPUT :
SORTED INTEGER ARRAY
1 15 22 34 56
SORTED FLOAT ARRAY
1.3 1.5 2.3 4.8 5.8
SORTED CHAR ARRAY
a b c d e

![](img/c847567204fa5bd1eb37c1263c328704_633_0.png)

Figure 13.1. Showing the output screen of program 13.3

### EXPLANATION

This time we have written a function template sort for sorting array of different data types. Logic of sorting has been used earlier with arrays so no need to discuss it again. In the main we have initialized three arrays of type int, float and char. When function sort(arr), sort(far) and sort(carr), three different versions of function template are generated and generic type TYPE is replaced by int, float and char respectively. Rest is easy to understand.

```cpp
/* PROG 13.4 SORTING ARRAY ELEMENTS USING FUNCTION TEMPLATE VER 2*/
#include <iostream.h>
#include <typeinfo.h>
#define S 5
```

```cpp
template<class TYPE>
void sort(TYPE arr[])
{
    int i,j;
    for(i=0;i<S;i++)
    for(j=i+1;j<S;j++)
    if(arr[j]>arr[i])
    {
        TYPE t=arr[i];
        arr[i]=arr[j];
        arr[j]=t;
    }
}

template<class TYPE>
void input(TYPE arr[])
{
    int i;
    cout << "Enter" << S << " " << typeid(arr[0]).name() << " numbers" << endl;
    for(i=0;i<S;i++)
    cin >> arr[i];
}

template<class TYPE>
void show(TYPE arr[])
{
    int i;
    for(i=0;i<S;i++)
    cout << arr[i] << " " << ",";
    cout << endl;
}

void main()
{
    int a[5];
    input(a);
    sort(a);
    cout << "SORTED ARRAY IS" << endl;
    show(a);
    float f[5];
}
```
