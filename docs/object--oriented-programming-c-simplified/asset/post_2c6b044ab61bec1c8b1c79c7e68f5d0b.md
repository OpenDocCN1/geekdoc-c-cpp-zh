

OUTPUT :
Caught exception of demo1 class
Caught exception of demo2 class

![](img/c847567204fa5bd1eb37c1263c328704_673_0.png)

Figure 14.7. Output screen of program 14.8

EXPLANATION : In the program we have declared two empty classes' demo1 and demo2. For i=1 object demo1 is thrown and for i=2 an object of demo2 is thrown. For catching object of different classes two catch blocks have been written. Note both catch block must be written inside the for loop.

```cpp
/* PROG 14.9 EXCEPTION HANDLING WITH INHERITANCE */

#include <iostream.h>
class demo1
{
};
class demo2 : public demo1
{
};
void main( )
{
for(int i=1;i<=2;i++)
{
try
{
if(i==1)
throw demo1();
else if(i==2)
throw demo2();
}
catch(demo1 d1)
{
cout<<"Caught exception of demo1 class \n";
}
catch(demo2 d2)
{
    cout << "Caught exception of demo2 class \n";
}
}
}
```

OUTPUT :
Caught exception of demo1 class
Caught exception of demo1 class

![](img/c847567204fa5bd1eb37c1263c328704_674_0.png)

Figure 14.8. Output screen of program 14.9

EXPLANATION : The program is similar to previous one but here we have made demo2 as derived class for demo1. Note the catch block for demo1 is written first. As demo1 is base class for demo2 as object thrown of demo2 class will be handled by the first catch block. That's why the output.

```cpp
/* PROG 14.10 EXCEPTION HANDLING IN CONSTRUCTOR VER 1 */
#include <iostream.h>
class demo
{
int num;
public :
demo( )
{
try
{
throw 25;
}
catch(int E)
{
cout << "Exception caught \n";
num = E;
}
}
void show()
{
cout << "num=" << num << endl;
}
};
void main()
{
demo d;
d.show();
}
```

OUTPUT :
Exception caught
num=25

![](img/c847567204fa5bd1eb37c1263c328704_675_0.png)

Figure 14.9. Output screen of the program 14.10

EXPLANATION : Though we cannot return any value from the constructor but with the help of try catch block we can. The program simply demonstrates how you can do this. In the constructor we throw an int constant 25 which is caught by the catch block. The value thrown 25 is assigned to data member num. This value is displayed by the show function.

```cpp
/*PROG 14.11 EXCEPTION HANDLING IN CONSTRUCTOR VER 2 */
#include <iostream.h>
class demo
{
public :
demo()
{
try
{
throw "hello from constructor";
}
catch(char* E)
{
cout << "Exception caught" << endl;
cout << E << endl;
}
};
void main()
{
    demo d;
}
```

OUTPUT :
Exception caught
hello from constructor

![](img/c847567204fa5bd1eb37c1263c328704_676_0.png)

Figure 14.10. Output screen of program 14.11

EXPLANATION : Here, we have thrown string object from the constructor. The same object is caught by the catch block.

```cpp
/*PROG 14.12 EXCEPTION HANDLING IN CONSTRUCTOR VER 3 */
#include <iostream.h>
class demo
{
    int num;
public :
    demo(int x)
    {
        try
        {
            if(x == 0)
            throw("Zero not allowed");
            num = x;
            show ( );
        }
        catch(char* exp)
        {
            cout << "Exception caught" << endl;
            cout << exp << endl;
        }
    }

    void show( )
    {
        cout << "Num = " << num << endl;
    }

};

void main( )
{
    int n;
    cout << "Enter a number" << endl;
    cin >> n;
    demo d(n);
}
```

OUTPUT :
(First Run)
Enter a number
35
Num = 35
(Second Run)
Enter a number
0
Exception caught
Zero not allowed

![](img/c847567204fa5bd1eb37c1263c328704_677_0.png)

Figure 14.11. Output screen of program 14.12

EXPLANATION : Before assigning a value to the data member num it is checked whether value is equal to 0 or not. If not it is assigned to num and displayed by a call to show function. If value is 0 an exception Zero not allowed is thrown.

```cpp
/*PROG 14.13 RE-THROWING AN EXCEPTION VER 1 */
#include <iostream.h>
void main( )
{
    try
    {
        try
        {
            throw 20;
        }
        catch(int)
        {
            cout << "Caught an exception inner catch\n";
            throw;
        }
    }
    catch(int x)
    {
        cout << "caught an int exception x=" << x << endl;
    }
}
```

OUTPUT :
Caught an exception inner catch
caught an int exception x=20

![](img/c847567204fa5bd1eb37c1263c328704_678_0.png)

Figure 14.12. Output screen of program 14.13

EXPLANATION : When exception is thrown it is caught by the inner catch block. The statement thrown in the next lines causes exception to be re-thrown exception is passed to the outer catch block which is then executed.

```cpp
/*PROG 14.14 RE-THROWING AN EXCEPTION VER 2 */
#include <iostream.h>
#include <math.h>
void main( )
{
  void check(int x);
  int x;
  cout << "Enter a +ve number \n";
  cin >> x;
  try
  {
    check(x);
  }
  catch(char* s)
  {
    cout << "Exception thrown in main \n";
    cout << s << endl;
  }
  cout << "Terminating main \n";
}
void check(int x)
{
  char* str = "cannot take square root of -ve numbers \n";
  try
  {
    if(x<0)
      throw str;
    else
      cout << "square root is " << sqrt(x) << endl;
  }
  catch(char*)
  {
    cout << "Caught exception in function\n";
    cout << "Rethrowing \n";
    throw;
  }
}
```

OUTPUT :
(First Run)
Enter a +ve number
25
square root is 5
Terminating main
(Second Run)
Enter a +ve number
-25
Caught exception in function
Rethrowing
Exception thrown in main
cannot take square root of -ve numbers
Terminating main

![](img/c847567204fa5bd1eb37c1263c328704_680_0.png)

Figure 14.13. Output screen of first run

![](img/c847567204fa5bd1eb37c1263c328704_680_1.png)

Figure 14.14. Output screen of second run

EXPLANATION : In the program within try block function check is called. Inside the check function we have one more try catch block. When a negative number is passed to the check function in the try block within catch, exception is thrown. This exception thrown is handled within the catch block external to check. After handling the exception it is re-thrown by using throw keyword. This re-thrown exception is handled by the catch block within main.

## 14.6 CATCHING ALL EXCEPTIONS

A single catch block can be used for catching all different types of exceptions. This is necessary in situations when we do not know in advance what particular types of exception may be thrown by the try block. In these situations we can write a generic catch block as shown :

```cpp
catch(...)
{
    Statements for handling exceptions;
}
```

Note the catch block has just three dots as its argument. We present an example of usage of this generic catch block.

```cpp
/*PROG 14.15 CATCHING ALL TYPES OF EXCEPTION WITH A SINGLE CATCH BLOCK
VER 1 */

#include <iostream.h>
void main( )
{
    int num = 10;
    for(num=10;num<=30;num+=10)
    {
        try
        {
            if(num == 20)
            throw("Good");
            else if(num < 20)
            throw num;
            else if(num > 20)
            throw 2.25f;
        }
        catch(...)
        {
            cout << "Caught an Exception \n";
        }
        cout << "Outside try catch block\n";
    }
}
```

OUTPUT :
Caught an Exception
Outside try catch block
Caught an Exception
Outside try catch block
Caught an Exception
Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_682_0.png)

Figure 14.15. Output screen of program 14.15

EXPLANATION : As we are having catch (...) block, all exception thrown of any type will be caught by this. On each iteration of for loop an exception of different types is thrown which is caught by catch (...) block.

```cpp
/*PROG 14.16 CATCHING ALL TYPES OF EXCEPTION WITH A SINGLE CATCH BLOCK
VER 2 */
#include <iostream.h>
class demo1
{
};
class demo2
{
};
class demo3
{
};
void main( )
{
    int num =10;
    for(num =10;num<=30;num+=10)
    {
        try
        {
            if(num == 20)
                throw new demo1();
            else if(num <20)
                throw new demo2();
            else if(num >20)
                throw new demo3();
        }
        catch(...)
        {
            cout << "Caught an Exception" << endl;
        }
        cout << "Outside try catch block" << endl;
    }
}
```

- OUTPUT :
- Caught an Exception
- Outside try catch block
- Caught an Exception
- Outside try catch block
- Caught an Exception
- Outside try catch block

![](img/c847567204fa5bd1eb37c1263c328704_683_0.png)

Figure 14.16. Output screen of program 14.16

EXPLANATION : The catch (...) block can catch exception thrown of user defined classes type. On 3 iteration of loop 3 exception of demo1, demo2 and demo3 type are thrown which is caught by catch (...) block.

## 14.7 SPECIFYING EXCEPTION FOR A FUNCTION

We can specify the types of exception for a function to be thrown as a list passed to throw. In this way we can restrict a function to throw only exception specified in the list and not any other types of exception. The general syntax of writing a function which specifies exception to be thrown as :

```cpp
return type function-name(function parameters)
throw (data-types)
{
    function definition;
}
```

