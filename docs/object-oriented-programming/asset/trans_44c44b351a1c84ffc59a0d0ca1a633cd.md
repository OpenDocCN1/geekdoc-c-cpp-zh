
使用 largest = maximum(i, j); 语句。最后，将显示 largest 变量的值。你还可以看到，maximum() 函数定义在 main() 函数之外。下一节将介绍向函数传递参数时遵循的规则。

## 向函数传递参数

在 C++ 中，函数的参数用于初始化函数定义中的参数。参数可以是变量、常量或表达式。向函数传递参数时，必须记住参数的数量和类型必须与函数定义中的参数相同。在调用函数时传递的参数称为实参，在定义函数时声明的参数称为形参。清单 33 显示了 Func5.cpp 文件，该文件涉及向用户定义的 sub() 函数传递参数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func5.cpp 文件）：

- 清单 33：向函数传递参数

```
#include <iostream.h>
void sub(int num1, int num2) // Arguments num1 and num2 are formal arguments.
{
    int num3;
    int num3 = num1 - num2;
    cout<<"The subtraction of two numbers is : "<<num3;
}
int main()
{
    int value1, value2;
    cout<<"Enter value1 :";
    cin>>value1;
    cout<<"Enter value2 :";
    cin>>value2;
    sub(value1, value2);//value1 and value2 are actual arguments of sub()
    return 0;
}
```

### 输出：

```
Enter value1 :8
Enter value2 :5
The subtraction of two numbers is : 3
```

在清单 33 中，value1 和 value2 是调用 sub(value1, value2) 的实参，而 num1 和 num2 是定义 void sub(int num1, int num2) 函数的形参。两个整型变量 value1 和 value2 的值分别从用户处获取。然后，将 value1 和 value2 作为参数传递给 sub() 函数。sub() 函数将 value1 变量的值减去 value2 变量的值，并将结果显示给用户。下一节将介绍如何从函数返回值。

## 从函数返回值

从函数返回值意味着函数必须返回一个值。返回值可以是 int、float、char 或数组。这意味着当调用函数时，函数体被执行，执行完成后，函数返回一个值。从函数返回值的语法如下：

```
<return_type> <function-name>(argument)
{
return <variable_name> or value;
}
```

在上述语法中，return_type 是任何数据类型，例如 char、int 和数组。return 语句必须在定义函数的右花括号之前位于函数体末尾。当函数返回值时，其数据类型必须与函数原型中的相同。清单 34 显示了 Func6.cpp 文件，其中定义了一个返回值的用户定义 sub() 函数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func6.cpp 文件）：

- 清单 34：从函数返回值

```
#include <iostream.h>
int sub(int num1, int num2)
{
int num3;
num3 = num1 - num2;
return num3; // function returns a value
}
int main()
{
int value1, value2, value3;
cout<<"Enter value1 :";
cin>>value1;
cout<<"Enter value2 :";
cin>>value2;
cout<<endl;
value3 = sub(value1, value2); // function call
cout<<"The subtraction of two number is :"<<value3;
return 0;
}
```

### 输出：

输入 value1 :7
输入 value2 :2
两个数字的差是 :5

在清单 34 中，定义了 sub() 函数，它接受两个整型变量作为参数并返回它们之间的差值。在 main() 函数中，从用户处接受整数值（value1 和 value2）并将其作为参数传递给 sub() 函数。sub() 函数返回的值存储在 value3 变量中并显示给用户。

还可以使用 void 关键字创建执行后不返回值的函数。下一节将讨论返回 void 的函数。

## 描述返回 void 的函数

在程序中，如果希望函数不返回任何值，可以使用 void 关键字作为函数返回类型。不返回任何值的函数称为返回 void 的函数。该函数在函数体末尾没有 return 语句的情况下终止，程序执行转移到调用函数的下一条语句。清单 35 显示了在 Func7.cpp 文件中使用 void 关键字定义函数（convert()）（你可以在 CD 的 code/chapter 2 文件夹中找到 Func7.cpp 文件）：

- 清单 35：从函数返回 void

```
#include <iostream.h>
void convert(float cel) // function definition with void
{
 float fahrenheit;
 fahrenheit = (cel*9)/5 + 32 ;
 cout<<"The equivalent temperature in fahrenheit is :"<<fahrenheit;
}

int main()
{
 float celsius;
 cout<<"Enter Celsius : ";
 cin>>celsius;
 cout<<endl;
 convert(celsius); // function call
 return 0;
}
```

### 输出：

输入摄氏度 : 33.56
等效华氏温度为 :92.408005

在清单 35 中，convert(float cel) 函数的返回类型定义为 void，这意味着当该函数终止时，它不会向调用程序返回任何值。这就是为什么你可以看到函数末尾没有使用 return 语句。

现在，让我们在下一小节中了解函数的默认参数。

## 指定默认参数

默认参数是在定义函数时提供其值的函数参数。在调用函数时，无需为默认参数传递值。如果为默认参数传递了值，则函数使用指定的值执行；如果在调用函数时未为默认参数指定值，则它采用默认值。默认值在声明函数时指定。例如，如果将函数声明为 float convert(float cel=100.0f)，则 convert() 函数有一个默认参数（float cel=100.0f），且 cel 的默认值为 100.0F。现在，如果以 convert(150.00F) 调用此函数，则参数 cel 将 150.00F 作为其值；如果以 convert() 调用此函数，则参数 cel 将采用默认值 100.00F。清单 36 显示了 Func8.cpp 文件中带有默认参数的函数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func8.cpp 文件）：

- 清单 36：创建带有默认参数的函数

```
#include <iostream.h>

float convert(float cel=100.0F) // function definition
{
 float fahrenheit;
 fahrenheit = (cel*9)/5 + 32 ;
 return fahrenheit;
}

int main()
{
 float celsius;
 cout<<"The equivalent temperature in fahrenheit is :"<<convert(); // function call
 return 0;
}
```

### 输出：

等效华氏温度为 :212

在清单 36 中，convert() 函数定义了带有默认参数 cel。该 convert() 函数将温度从摄氏度转换为华氏度，并将华氏温度返回给调用程序。cel 参数的默认值指定为 100.00F。最后，从 main() 函数调用 convert() 函数，并将 convert() 函数返回的值显示给用户。下一小节将讨论如何按值和按引用调用函数。

## 描述按值调用和按引用调用

在 C++ 中，调用函数有两种方式，即按值调用和按引用调用。在按值调用中，变量的副本被传递给函数；在按引用调用中，变量的内存地址被传递给函数。

按值调用意味着将参数的值传递给函数，在传递给函数之前，该值被分配给内存中的新变量。以下代码片段显示了带有按值调用的函数调用：

```
int num1=5;
int num2=7;
swap(num1, num2);
```

在上述代码片段中，两个整型变量 num1 和 num2 分别被赋值为 5 和 7。然后，将这些变量（num1 和 num2）传递给 swap() 函数。swap() 函数的原型如下代码片段所示：
