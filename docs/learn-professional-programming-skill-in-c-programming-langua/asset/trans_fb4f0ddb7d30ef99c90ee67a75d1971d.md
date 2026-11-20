

```cpp
cout<<"The address of x = "<<&x<<"\n";
cout<<"The address of y = "<<&y<<"\n";
cout<<"The value of y = "<<y;
getch();
return 0;
}
```

该程序的输出如下：

```
The value of x = 2
The value of x = 2
The address of x = 0x8f83fff4
The address of x = 0x8f83fff4
The address of y = 0x8f83fff2
The value of y = 0x8f83fff4
```

## 指向指针的变量

存储另一个指针变量内存地址的指针变量称为指向指针的变量（pointer-to-pointer variable）。要声明指向指针的变量，在其名称前使用两个星号 * 字符。这两个星号 * 字符表示指向指针的变量。为其他指针变量声明指针变量没有限制。例如，我们也可以声明指向指针的指针变量（pointer-to-pointer-to-pointer variable）。要声明指向指针的指针变量，同样在其名称前使用三个星号 * 字符；要声明指向指针的指针的指针变量（pointer-to-pointer-to-pointer-to-pointer variable），在其名称前使用四个星号 * 字符，依此类推。因此，用一个星号字符声明的指针变量称为指针变量，用两个星号字符声明的指针变量称为指向指针的变量，用三个星号字符声明的指针变量称为指向指针的指针变量，用四个星号字符声明的指针变量称为指向指针的指针的指针变量，依此类推。下面的声明详细说明了指向指针的变量：

```
int *a;           //Pointer variable
int **b;          //Pointer-to-Pointer variable
int ***c;         //Pointer-to-Pointer-to-Pointer variable
int ****d;        //Pointer-to-Pointer-to-Pointer-to-Pointer variable
int *****e;       //Pointer-to-Pointer-to-Pointer-to-Pointer-to-
                  //Pointer variable
```

在上面的声明中，我们声明了五个整型指针变量。第一个指针变量是一个简单的指针变量，存储非指针整型变量的内存地址，而其余四个指针变量存储其他指针变量的内存地址。我们可以为每种数据类型声明指向指针的变量。下面的程序详细说明了指向指针的变量：

## 程序 # 3

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
    int x = 2;
    int *y;       //declare pointer variable
    int **z;      //declare pointer-to-pointer variable
    y = &x;       //store the address of x into y
    z = &y;       //store the address of y into z
    cout<<"The value of x = "<<x<<"\n";
    cout<<"The value of x = "<<*y<<"\n";
    cout<<"The value of x = "<<**z<<"\n";
    cout<<"The value of x = "<<***(&z)<<"\n";
    cout<<"The address of x = "<<&x<<"\n";
    cout<<"The address of x = "<<y<<"\n";
    cout<<"The address of x = "<<*(&y)<<"\n";
    cout<<"The address of x = "<<**z<<"\n";
    cout<<"The address of x = "<<*z<<"\n";
    cout<<"The value of y = "<<y<<"\n";
    cout<<"The value of y = "<<*z<<"\n";
    cout<<"The address of y = "<<&y<<"\n";
    cout<<"The address of y = "<<z<<"\n";
    cout<<"The address of y = "<<*(&z)<<"\n";
    getch();
    return 0;
}
```

该程序的输出如下：
The value of x = 2
The value of x = 2
The value of x = 2
The value of x = 2
The value of x = 2
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The value of y = 0x8f8dfff4
The value of y = 0x8f8dfff4
The address of y = 0x8f8dfff2
The address of y = 0x8f8dfff2
The address of y = 0x8f8dfff2

## 函数指针

函数指针是一个存储函数内存地址的指针变量。每个函数都像变量一样具有一个内存地址。当我们声明一个函数时，会为其分配一个内存地址。如果我们想将函数的内存地址存储在指针变量中，则需要声明一个函数指针变量，因为普通指针变量没有存储函数内存地址的能力。函数指针变量存储函数的内存地址，并且可以像普通函数调用一样调用或呼叫该函数。函数指针变量是一个指针变量，但其声明与函数声明相似。函数指针变量具有返回类型，并且像函数一样接受参数列表。函数指针变量的声明与我们要存储其内存地址的函数的声明相似。如果我们想为某个函数声明函数指针变量，则函数指针变量的返回类型和参数列表必须与我们要存储其内存地址的函数的返回类型和参数列表相似。以下是函数指针变量的一般声明：

```
Return_type (*Variable_name) (Parameters_list);
```

Return_type 表示函数指针变量的返回类型，Variable_name 表示我们要声明的函数指针变量的名称，Parameter_list 表示参数列表。函数指针变量的参数列表必须与我们要为其声明函数指针变量的函数的参数列表相似。函数指针变量的返回类型也与函数的返回类型相似。例如，如果函数的返回类型是 void，则函数指针变量的返回类型也必须是 void；同样，如果函数的返回类型是整型，则函数指针变量的返回类型也必须是整型，依此类推。要将函数的内存地址赋给函数指针变量，我们只需将函数名赋给函数指针变量，而无需使用取地址符 & 运算符，因为就像数组一样，函数名是函数的基地址。

## 使用函数指针调用或呼叫函数

当我们使用函数指针变量调用或呼叫函数时，我们声明一个函数指针变量，将函数的内存地址存储在函数指针变量中，然后调用或呼叫该函数。函数指针变量的返回类型和参数列表必须与我们要调用或呼叫的函数的返回类型和参数列表相同。要调用或呼叫函数，函数的内存地址存储在函数指针变量中，然后调用或呼叫该函数。要将函数的内存地址赋给函数指针变量，只需使用赋值运算符将函数名赋给函数指针变量。以下是将函数的内存地址赋给函数指针变量的一般语法：

Function_Pointer_Variable = Function_name

在上面的声明中，Function_Pointer_Variable 表示函数指针变量，Function_name 表示我们要将其内存地址存储在函数指针变量中的函数的名称。当我们将函数的内存地址赋给函数指针变量后，则使用以下两种语法通过函数指针变量调用或呼叫该函数：

| 语法 # 1 | 语法 # 2 |
| --- | --- |
| (*Function_Pointer_Variable)(); | Function_Pointer_Variable (); |

函数指针变量的上述两种语法用于调用或呼叫函数。在上述声明中，Function_Pointer_Variable 表示函数指针变量的名称，最后一对小括号 () 表示函数指针变量的参数列表。如果我们想使用函数指针变量将值从函数调用点传递到函数体，则将这些值赋给函数指针变量的参数；如果不想向函数传递任何值，则在函数指针变量的括号内使用 void 关键字。函数指针变量的第一种语法使用星号运算符，而第二种语法不使用星号运算符。函数指针变量的上述两种语法都用于调用或呼叫函数。

