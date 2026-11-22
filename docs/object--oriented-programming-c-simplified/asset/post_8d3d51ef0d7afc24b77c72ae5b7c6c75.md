
## 5.6 CALL BY REFERENCE Vs CALL BY ADDRESS

To compare call by reference and call by address we consider a function change as :

Table : Shows the Difference between Call by Address and Call by Reference

| Call By Address | Call By Reference |
|---|---|
| void change(int *, int *);<br>void change(int * x, int *y)<br>{<br>*x = *x + 10;<br>*y = *y + 20;<br>}<br>int a = 10, b = 20;<br>change (&a, &b); | void change (int &, int &);<br>void change(int & x, int & y)<br>{<br>x = x + 10;<br>y = y + 20;<br>}<br>int a = 10, b = 20;<br>change(a, b); |

Let CBA -> CALL BY ADDRESS
    CBR -> CALL BY REFERENCE

Now, we can see that in call by address (CBA) declaration we have to write int* and while calling function we write we pass address of variable a and b as change (&a, &b). In case of call by reference (CBR), in the declaration we write int & and in calling we write change (a, b).

When the function is called in CBA, address of a and b are passed and new location are created for formal parameters x and y. In case of CBR only reference of a and b is created i.e., new name for the location a and b is created, but no new location is created for x and y.

As we can see from the columns CBR approach looks neat and clean as compare to CBA approach.

## POINTER Vs REFERENCE

- (a) A reference is a constant pointer. This is not the case with pointer.
- (b) During function call with reference we write show (a) but with pointer we write show (&a).
- (c) We cannot create an array of reference, but array of pointers can be created.
- (d) A reference has to be initialized when declared. This is not the case with pointer.

## 5.7 RETURN BY REFERENCE

In the normal function call, if function return some value of any type the function call is put on to the right side of assignment operator and variable which stores the value is written on to the left hand side. But in C++ a function can return by reference which means that function call can be put on to the left hand side of = operator (assignment operator). As the function by reference we will have to provide some value to it on the right hand side. The general syntax of a function returning by reference is as shown below :

```
return_type & function_name (arguments)
{
    function body;
}
```

Inside the function, the function must not return the reference of any local variable as local variable dies as soon as control goes out of scope. So either you return the reference of any local variable or pass argument to the function by reference. I present few examples for better understanding point of view.

/*PROG 5.14 DEMO OF RETURN BY REFERENCE VER 1*/

```cpp
#include <iostream.h>
#include <conio.h>

int x;

int & retref(int p)
{
    x = x + p;
    return x;
}

void main( )
{
    clrscr( );

    retref(5) = 45;

    cout << "x=" << x << endl;
    getch( );
}
```

OUTPUT :
x=45

EXPLANATION : In return by reference as stated above function call can appear in the left hand side of assignment operator. The program simply demonstrate how to do this. The function retref returns reference of x which is a global variable. In the function we pass 5. This value 5 is collected in p and function returns reference of x. As function return by reference and a reference has to be initialized so x contains a value 45.

Note: Never return reference of a local variable as local variable dies as soon as control returns from the function and what is the use of value of a variable which no longer exists.

/*PROG 5.15 DEMO OF RETURN BY REFERENCE VER 2*/

```cpp
#include <iostream.h>
#include <conio.h>
int & greater(int &a, int &b)
{
    return a > b ? a : b;
}
void main( )
{
    int x, y;
    clrscr();
    cout << "Enter the value of x and y\n";
    cin >> x >> y;
    greater(x, y) = 501;
    cout << "Greater will have reward of 501\n";
    cout << "x=" << x << " y=" << y << endl;
    getch();
}
```

OUTPUT :
Enter the value of x and y
23 45
Greater will have reward of 501
x=23 y=501

EXPLANATION : In the program the function greater takes two parameter of type int by reference and return an int by reference. As the function greater by reference we can put this function on the left hand side of assignment (=) operator. When the statement greater(x,y)=501; executes, the reference parameter x and y in function greater appear as int & a = x and int & b = y. The function finds maximum of a and b and returns reference of maximum value. Here in the program maximum was y (45) so function greater returns reference of y. In the main the statement becomes y = 501; and y gets value 501.

/*PROG 5.16 DEMO OF RETURN BY REFERENCE VER 3*/

```cpp
#include <iostream.h>
#include <conio.h>
#define S 5

int a[S], *p;

void main()
{
    int i;
    int *& fun();
    int b[] = {1, 2, 3, 4, 5};

    clrscr();
    cout << "Before calling function\n";
    for (i = 0; i <= S; i++)
        cout << a[i] << " ";
    cout << endl;
    fun() = b;
    cout << "After calling function";
    cout << endl;
    for (i = 0; i <= S; i++)
        cout << p[i] << " ";
    cout << endl;
    getch();
}
int* & fun()
{
    p = a;
    return p;
}
```

OUTPUT :
Before calling function

0 0 0 0 0

After calling function

12345

EXPLANATION : The function declaration int* & fun ( ); tells the compiler that function fun returns a reference to an int type pointer. In the main we are creating an array b with 5 values. The array a is global and has all its elements initialized to zero. The statement fun ( ) = b; calls the function fun ( ) first. In the function we initially assign the base address of the array a to p and return the p. In the main fun ( ) = b; becomes p = b i.e., p points to array b. Now p can be treated as an integer array which prints elements of b.

## 5.8 INLINE FUNCTION

Inline functions are functions which are expanded inline. To make a function inline we simply put keyword inline before the functions definitions. These functions are different from normal functions that in normal function call control is transferred to the place where the actual function definition is written. For example, consider the following dummy code of the program:

```
void main( )
{
    void show( );
    statements;
    statements;
    show( ); //function called here
    statements; // next statement where function returns
    statements;
}
void show( )
{
    statements;
    statements;
    statements;
}
```

During the execution of the program when function call show is encountered, compiler saves the state of various registers, variables occurred in the program prior to function call show. It also saves the address of the next instruction after the function call show as it has to return to this statement when function show returns. All these are saved onto the stack as stack-frame or activation record. The body of the function show is executed. When the function is about to return, before returning it pops up the various values from the stack-frame and in the end pops the address from where it has to resume. This address is put into the program counter and execution resumes from the statement following function call show.

All these calling the function, saving registers, variables, and return address in stack-frame, popping them back when function returns causes overhead. As these will be done for every function call.

Inline function does not work in the way as explained above manner. They are expanded where they are called. That is the whole body of the inline function is put at the place where function was called. This saves time as there is no control transfer, no saving and popping back from stack-frame. So inline function executes faster than normal function. But at the place of inline function call, the code is expanded. If you have called inline function from 100 places in your program, the code will be expanded 100 places in your program thus increasing program size. So a trade-off between program size and execution efficiency is there. The general syntax of defining the inline functions as:

```
inline return type function_name (parameters)
{
    function definition;
}
```

## Some Important Points About Inline Function

- 1. Inline function is a request to the compiler thus inline function may not work as inline sometimes. In this regard they differ from macro, which work as macro always.
- 2. Inline function executes faster than normal function.
- 3. Strict type checking is performed for variables that are passed as arguments, which is not done in case of macro.
- 4. Inline function does not produce side effects whereas macro does.
- 5. All inline functions must be defined prior to their use.
- 6. Inline function does not work as inline when code contains loops, recursions, goto, switch, static variable etc.
- 7. They are used where function definition are small so calling cost and overhead for normal functions can be minimized.

/*PROG 5.17 DEMO OF INLINE FUNCTION VER 1*/

```cpp
#include <iostream.h>
#include <conio.h>

inline void show()
{
    cout << "Hello from inline show\n";
}

void main()
{
    clrscr();
    show();
    getch();
}
```
