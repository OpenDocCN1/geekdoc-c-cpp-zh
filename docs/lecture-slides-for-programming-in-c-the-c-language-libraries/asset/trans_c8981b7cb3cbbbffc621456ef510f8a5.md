

- switch 语句也可以包含初始化器：

  ```
  switch (initializer; expression)
      statement
  ```

- 上述结构等价于：

  ```
  {
      initializer;
      switch (expression)
          statement
  }
  ```

## 无初始化器的示例：

```
int x = someValue;
switch (x) {
case 0:
// Note that there is no break here.
case 1:
std::cout << "x is 0 or 1\n";
break;
case 2:
std::cout << "x is 2\n";
break;
default:
std::cout << "x is not 0, 1, or 2\n";
break;
}
```

## 带初始化器的示例：

```
int get_value();
switch (int x = get_value(); x) {
case 0:
case 1:
    std::cout << "x is 0 or 1\n";
    break;
case 2:
    std::cout << "x is 2\n";
    break;
default:
    std::cout << "x is not 0, 1, or 2\n";
    break;
}
```

- 循环结构

- 语法形式为：

  ```
  while (expression)
  statement
  ```

- 如果表达式为真，则执行语句；此过程重复，直到表达式变为假

- 为了在循环体中执行多条语句，必须使用花括号将多条语句分组为单条语句

  ```
  while (expression) {
  statement1
  statement2
  statement3
  ...
  }
  ```

- 建议始终使用花括号，即使循环体只包含一条语句

## while 语句：示例

```
// print hello 10 times
int n = 10;
while (n > 0) {
    std::cout << "hello\n";
    --n;
}
```

```
// loop forever, printing hello
while (true) {
    std::cout << "hello\n";
}
```

## for 语句

- 循环结构

- 具有以下语法：

  ```
  for (statement1; expression; statement2)
  statement3
  ```

- 首先执行语句1；然后，当表达式为真时，执行语句3，随后执行语句2

- 语句1 和 语句2 可以省略；如果省略，表达式视为真

- 要在循环体中包含多条语句，必须使用花括号将多条语句分组为单条语句；建议始终使用花括号，即使循环体只包含一条语句：

  ```
  for (statement1; expression; statement2) {
  statement3,1
  statement3,2
  ...
  }
  ```

- 在语句1 中声明的任何对象在 for 循环结束后立即超出作用域

- 考虑 for 循环：

  ```
  for (statement1; expression; statement2)
  statement3
  ```

- 上述 for 循环可以等价地用 while 循环表示如下（continue 语句的行为除外，将在后面讨论）：

  ```
  {
    statement1;
    while (expression) {
      statement3
      statement2;
    }
  }
  ```

## 循环体中包含单条语句的示例：

```cpp
// Print the integers from 0 to 9 inclusive.
for (int i = 0; i < 10; ++i)
    std::cout << i << '\n';
```

## 循环体中包含多条语句的示例：

```cpp
int values[10];
// ...
int sum = 0;
for (int i = 0; i < 10; ++i) {
    // Stop if value is negative.
    if (values[i] < 0) {
        break;
    }
    sum += values[i];
}
```

## 关于作用域规则假设错误的示例：

```cpp
for (int i = 0; i < 10; ++i) {
    std::cout << i << '\n';
}
++i; // ERROR: i no longer exists
```

- 用于遍历范围中元素的 for 循环变体

- 示例：

```
int array[4] = {1, 2, 3, 4};
// Triple the value of each element in the array.
for (auto&& x : array) {
    x *= 3;
}
```

- 基于范围的 for 循环很好，因为它清楚地表达了程序员的意图（即，遍历集合中的每个元素）

## do 语句

- 循环结构

- 具有以下一般语法：

```
do
    statement
while (expression);
```

- 执行语句；
- 然后，求值表达式；
- 如果表达式为真，则整个过程从头开始重复

- 要在循环体中执行多条语句，必须使用花括号将多条语句分组为单条语句

```
do {
    statement1
    statement2
    ...
} while (expression);
```

- 建议始终使用花括号，即使循环体只包含一条语句

- 循环体中包含单条语句的示例：

```
// delay by looping 10000 times
int n = 0;
do
    ++n;
while (n < 10000);
```

- 循环体中包含多条语句的示例：

```
// print integers from 0 to 9 inclusive
int n = 0;
do {
    std::cout << n << '\n';
    ++n;
} while (n < 10);
```

- break 语句会立即终止封闭的循环或 switch

- 示例：

```
// Read integers from standard input until an
// error or end-of-file is encountered or a
// negative integer is read.
int x;
while (std::cin >> x) {
if (x < 0) {
break;
}
std::cout << x << '\n';
}
```

## continue 语句

- continue 语句会立即开始封闭循环的下一次迭代

- 示例：

```
int values[10];
...
// Print the nonzero elements of the array.
for (int i = 0; i < 10; ++i) {
    if (values[i] == 0) {
        // Skip over zero elements.
        continue;
    }
// Print the (nonzero) element.
    std::cout << values[i] << '\n';
}
```

## goto 语句

- goto 语句将控制权转移到由标签指定的另一条语句

- 通常应尽量*避免使用 goto 语句*

- 编写良好的代码很少有正当理由使用 **goto 语句**

- 示例：

```
int i = 0;
loop: // label for goto statement
do {
    if (i == 3) {
        ++i;
        goto loop;
    }
    std::cout << i << '\n';
    ++i;
} while (i < 10);
```

- 使用 **goto** 有一些限制（例如，不能跳过与 **goto** 位于同一块中的初始化）

```
goto skip; // ERROR
int i = 0;
skip:
++i;
```

## 第 2.3.5 节

## 函数

- **实参**（又称 **实际参数**）：实参是由调用者提供给函数的值；出现在函数调用运算符的括号中

- **形参**（又称 **形式参数**）：形参是作为函数一部分声明的对象/引用，在进入函数时获取值；出现在函数定义/声明中

- 尽管术语滥用，但形参和实参常被互换使用

- **返回值**：从函数传回给调用者的结果

```cpp
int square(int i) { // i is parameter
    return i * i; // return value is i * i
}
```

```cpp
void compute() {
    int i = 3;
    int j = square(i); // i is argument
}
```

函数声明引入命名函数的标识符，并指定函数的以下属性：

- 参数个数
- 每个参数的类型
- 返回值的类型（如果未自动推断）

示例：

```
bool isOdd(int); // declare isOdd
bool isOdd(int x); // declare isOdd (x ignored)
```

函数定义提供函数声明中包含的所有信息，以及函数体的代码

示例：

```
bool isOdd(int x) { // declare and define isOdd
    return x % 2;
}
```

函数声明和定义最基本的语法是将返回类型放在开头（即，前置返回类型语法）

函数声明的基本语法：

```
_return_type function_name(parameter_declarations);
```

函数声明示例：

**int min(int, int);**
**double square(double);**

函数定义的基本语法：

```
_return_type function_name(parameter_declarations)
{
    statements
}
```

函数定义示例：

**int min(int x, int y) {return x < y ? x : y;}**
**double square(double x) {return x * x;}**

## 后置返回类型语法

- 使用后置返回类型语法时，返回类型位于参数声明之后，并使用 auto 作为通常放置返回类型的位置的占位符

- 函数声明的后置返回类型语法：

  ```
  auto function_name(parameter_declarations) -> return_type;
  ```

- 函数声明示例：

  ```
  auto min(int, int) -> int;
  auto square(double) -> double;
  ```

- 函数定义的后置返回类型语法：

  ```
  auto function_name(parameter_declarations) -> return_type
  {
  statements
  }
  ```

- 函数定义示例：

  ```
  auto min(int x, int y) -> int
  {return x < y ? x : y;}
  auto square(double x) -> double {return x * x;}
  ```

