

用户定义的函数是在编写程序时由用户定义的。库函数是指其功能已由他人开发并可供用户使用的函数。main 是一个用户定义的函数，因为对 main 函数的功能始终由用户通过编写其函体来添加。

### 9. 我们为什么要在程序中包含头文件？它们的作用是什么？

向后参考：参阅第 5.3.1.2.1 节，了解头文件作用的描述。

### 10. 实际参数和形式参数这两个术语是什么意思？

向后参考：参阅第 5.3.1.1.32 节（第 4 点），了解实际参数和形式参数的描述。

### 11. 向函数传递参数有哪些不同的方式？

向后参考：参阅第 5.3.1.1.3.4.1 节和第 5.3.1.1.3.4.2 节，了解按值传递和按引用传递的描述。

### 12. C 语言实际上有按引用传递吗？

不，C 语言实际上没有按引用传递。C 语言始终按值传递参数。按引用调用是通过按值传递地址来人为模拟的。在按引用调用中，作为实际参数给出的左值会被复制到指针类型的参数中。

### 13. 数组如何传递给函数？

数组始终按引用传递。这里的“数组”指整个数组，而非单个数组元素。

向后参考：参阅第 5.3.1.1.4 节，了解将数组传递给函数的描述。

### 14. return 语句有哪些不同的形式？每种形式的具体用途是什么？

向后参考：参阅第 5.3.1.1.3.3.1 节，了解 return 语句的描述。

### 15. 有人说“函数只能返回一个值”。难道我不能通过编写 return value1, value2, value3 来返回多个值吗？

向后参考：参阅第 5.3.1.1.3.3.1 节（第 4 点）来回答这个问题。

### 16. 一个函数在其函体中可以有多个 return 语句吗？

是的，一个函数在其函体中可以有多个 return 语句。在函数函体中可以放置的 return 语句数量没有限制。例如，以下代码片段是有效的：

```
int func()
{
    return 1;                //<-Control returns from this point
    printf("This can never be executed"); //<- This point onwards, code is unreachable
    return 2;
    return 3;
    printf("There are multiple return statements");
}
```

虽然可以在函数函体内放置多个 return 语句，但只有在控制流逻辑中首先出现的那个会被执行。执行该 return 语句后，程序控制权返回到调用函数，而该 return 语句之后出现的其余语句将保持不可达。

编译上述代码时，不会出现错误，但编译器会发出警告消息“Unreachable code in function func”。此警告是由于程序控制权在执行第一个 return 语句后返回到调用函数，因此永远无法到达代码的后半部分。

### 17. 我编写了以下代码片段来计算圆的面积。它输出的是 78.000000，而不是圆面积的实际值，即 78.537498。为什么？

```c
circle_area(int);
main()
{
    int rad=5.5;
    float area;
    area=circle_area(rad);
    printf("The area of circle is %f",area);
}
circle_area(int rad)
{
    float area;
    area=3.14159*rad*rad;
    return area;
}
```

> 向后参考：参阅第 5.3.1.1.3.3.1 节（第 2(f) 点）来回答这个问题。

### 18. 在我迄今编写的程序中，我收到了警告消息“Function should return a value”。这是什么意思？

如果给定函数的返回类型不是 void，且函数函体中未使用 return 语句返回任何值，则会出现此警告消息。例如，考虑以下代码片段：

```c
main()
{
    printf("Warning message");
}
```

编译上述代码时会给出警告消息：“Function should return a value”。消除此警告有三种不同的方法：

| 方式 I | 方式 II | 方式 III |
| :--- | :--- | :--- |
| `main()`<br>`{`<br>`printf("Warning message");`<br>`return 0;`<br>`}` | `void main()`<br>`{`<br>`printf("Warning message");`<br>`}` | `#pragma warn -rvl`<br>`main()`<br>`{`<br>`printf("Warning message");`<br>`}` |
| **方式 I** | **方式 II** | **方式 III** |

编译上述代码不会生成警告消息，因为：

- 1. 方式 I 返回一个整数值。
- 2. 方式 II 将返回类型声明为 void。
- 3. 方式 III 使用 pragma 指令配置编译器，使其不生成“Function should return a value”警告消息。

> 前向参考：pragma 指令（第 8 章）。

### 19. 警告和错误有什么区别？

警告只是指示可能出问题的一个指标，而错误是通知已发生某些错误（即语法违规）。编译器可以配置为关闭警告消息的显示，但无法阻止其显示错误消息。

### 20. 函数的返回类型可以是数组类型或函数类型吗？

不。函数的返回类型应为 void 或除数组类型和函数类型以外的对象类型。数组和函数以与它们传递给被调用函数相同的方式返回到调用函数，即通过指针。例如，考虑以下代码片段：在代码 I (a) 中，函数 fun_returning_array 的返回类型是数组类型。给定代码编译时会报错。代码 I (b) 展示了代码 I (a) 的修正版本，其中数组 arr 通过指针（即数组第一个元素的地址）返回。在代码 II (a) 中，函数 area_of_square 通过指针传递给函数 fun。在代码 II (b) 中，函数 fun 通过指针返回函数 area_of_square。

| 代码 I (a)（返回类型为数组类型） | 代码 I (b)（返回类型为指针） |
| :--- | :--- |
| `int[3] fun_returning_array():`<br>`main()`<br>`{`<br>`int *ptr;`<br>`ptr=fun_returning_array();`<br>`printf("%d %d %d",ptr[0],ptr[1],ptr[2]);`<br>`}`<br>`int[3] fun_returning_array()`<br>`{`<br>`int arr[3]={1,2,3};`<br>`return arr;`<br>`}` | `int* fun_returning_array():`<br>`main()`<br>`{`<br>`int *ptr;`<br>`ptr=fun_returning_array();`<br>`printf("%d %d %d",ptr[0],ptr[1],ptr[2]);`<br>`}`<br>`int* fun_returning_array()`<br>`{`<br>`int arr[3]={1,2,3};`<br>`return arr;`<br>`}` |

```
int area_of_square(int side)
{
    return side*side;
}
int fun(int (*fun_name)(int))
{
    //The parameter fun_name contains the address of function
    //area of square
    return fun_name(2);
    //The function area of square is called with argument 2. The
    //result returned by the function area_of_square is returned
    //by the function fun
}
main()
{
    //The function fun is called with the name of function
    //area_of_square as an argument
    printf("Area is %d"(fun(area_of_square));
}
```

```
int area_of_square(int side)
{
    return side*side;
}
int(*fun())(int)
{
    //Function fun accepts no argument. It returns a pointer to
    //a function that accepts an integer and returns an integer
    return area_of_square;
}
main()
{
    //The function fun is called without any argument. It returns a
    //pointer to the function area_of_square. The returned
    //pointer is used to call the function area_square with
    //argument 2
    printf("Area is %d"(fun()(2));
}
```

代码 II (a)（将函数传递给函数）

代码 II (b)（通过指针返回函数）

### 21. 什么是激活记录？

> 向后参考：参阅第 5.3.1.1.7.3.1.1 节，了解激活记录的描述。

### 22. 什么是递归？递归相对于迭代的优缺点是什么？

> 向后参考：参阅第 5.3.1.1.7.1 节，了解直接递归和间接递归的描述。

递归相对于迭代的优缺点如下：

| 迭代 | 递归 |
| :--- | :--- |
| 1. 就性能而言，迭代优于递归 | 1. 递归的性能不如迭代。递归涉及反复调用同一函数。函数调用的执行耗时，因为在将控制权传递给被调用函数之前，需要保存调用函数的整个状态。因此，宝贵的计算时间被浪费在记账任务上 |
| 2. 迭代函数的内存需求少于递归函数 | 2. 递归涉及函数调用。每个函数调用都需要创建一个激活记录，这占用一些内存。激活记录所需的内存与递归函数中声明的局部变量数量成正比 |

