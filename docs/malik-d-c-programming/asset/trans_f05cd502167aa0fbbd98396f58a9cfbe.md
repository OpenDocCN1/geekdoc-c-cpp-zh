

- i. 类 `ios` 是所有流类的基类。(7)

- j. 在保护继承中，基类的私有成员是派生类的保护成员。(8)

- k. 在组合中，一个类的一个或多个成员是另一个类类型的对象。(9)

### 2. 假设 `vehicle` 是一个定义车辆基本属性的类。绘制一个类层次结构，其中几个类派生自类 `vehicle`，然后其他类再派生自从类 `vehicle` 派生出的类。(1, 2)

### 3. 假设类 `employeeType` 派生自类 `personType`（参见第10章中的示例10-10）。举出可以添加到类 `employeeType` 的成员（数据和函数）的示例。同时，编写你从类 `personType` 派生的类 `employeeType` 的定义。(2, 3, 4)

### 4. 考虑第10章示例10-8中定义的类 `circleType`。假设类 `sphereType` 派生自类 `circleType`。(2, 3, 4)

- a. 列举一些可以添加到类 `sphereType` 的函数和/或数据成员。

- b. 编写类 `sphereType` 的定义。

- c. 编写类 `sphereType` 的成员函数定义。

### 5. 考虑以下语句：

```cpp
class personalComputers: public computers
{
... 
};
```

- a. 在此声明中，哪个类是基类，哪个类是派生类？(2)

- b. 这种继承的类型是什么？(2)

### 6. 考虑以下语句：

```cpp
class fruits: food
{
... 
};
```

- a. 在此声明中，哪个类是基类，哪个类是派生类？(2)

- b. 这种继承的类型是什么？(2)

### 7. 考虑以下类定义：

```cpp
class circle
{
public:
    void print() const;
    void setRadius(double);
    void setCenter(double, double);
    void getCenter(double&, double&);
    double getRadius();
    double area();
    circle();
    circle(double, double, double);
private:
    double xCoordinate;
    double yCoordinate;
    double radius;
};

class cylinder: public circle
{
public:
    void print() const;
    void setHeight(double);
    double getHeight();
    double volume();
    double area();
    cylinder();
    cylinder(double, double, double, double);
private:
    double height;
};
```

假设你有以下声明：
`cylinder newCylinder;`

确定对象 `newCylinder` 的私有成员。(2)

### 8. 假设你有练习7中的声明。编写类 `circle` 和 `cylinder` 的成员函数定义。找出类 `cylinder` 中覆盖类 `circle` 成员函数的成员函数。(2, 3, 4)

### 9. 考虑以下类定义：

```cpp
class temp
{
public:
    void print() const;
    void setDescription(string);
    void setX(double);
    string getDescription();
    double getX();
    temp();
    temp(string, double);
private:
    string description;
    double x;
};
```

以下类定义有什么问题？(2)

```cpp
class derivedFromTemp : public temp
{
public:
    void print();
    void setZ(double);
    double getZ();
    double power ();
    //returns x to the power of z.

private:
    double z;
}
```

### 10. 假设类 `temp` 的定义如练习9所示。考虑以下类定义：(2, 3, 4)

```cpp
class derivedFromTemp : public temp;
{
public:
    void print ();
    //outputs the values of all the instance variables.
    void setZ(double);
    //sets the value of z according to the parameter.
    double getZ();
    //returns the value of z.
    double power () const;
    //returns x to the power of z.

derivedFromTemp ();
//sets the values of instance variables to "",
//0.0, and 0.0, respectively.
derivedFromTemp(string, double, double);
//sets the values of instance variables according
//to the parameters.

private:
    double z;
}
```

- a. 找出并纠正类 `derivedFromTemp` 定义中的错误（如有）。同时，给出该类的正确定义。

- b. 在纠正类 `derivedFromTemp` 定义中的错误（如有）后，编写类 `derivedFromTemp` 的成员函数定义。

### 11. 考虑以下语句：(3)

```cpp
class base
{
public:
    void print() const;
    void set(int, int);
    void get(int&, int&);
    base();
    base(int, int);

private:
    int a;
    int b;
};

class derived: public base
{
public:
    .
    .
    .

private:
    int c;
};
```

- a. 假设类 `derived` 覆盖了类 `base` 的函数 `print`。类 `derived` 中函数 `print` 的函数头是什么？

- b. 假设该类重载了类 `base` 的函数 `set` 和 `get`。这些函数在类 `derived` 中的函数头是什么？

### 12. 解释在派生类中覆盖和重载基类成员函数的区别。(3)

### 13. 假设类 `three` 派生自类 `two`，类 `two` 派生自类 `one`，且每个类都有实例变量。假设类 `three` 的一个对象进入其作用域，因此这些类的构造函数将执行。确定这些类构造函数执行的顺序。(4)

### 14. 考虑以下类定义：(2, 8)

```cpp
class smart
{
public:
    void print() const;
    void set(int, int);
    int sum();
    smart();
    smart(int, int);
private:
    int x;
    int y;
    int secret();
};

class superSmart: public smart
{
public:
    void print() const;
    void set(int, int);
    int manipulate();
    superSmart();
    superSmart(int, int, int);
private:
    int z;
};
```

- a. 类 `smart` 的哪些 `private` 成员（如果有）是类 `superSmart` 的 `public` 成员？

- b. 类 `smart` 的哪些成员、函数和/或数据在类 `superSmart` 中可直接访问？

### 15. 假设类 `smart` 和 `superSmart` 的定义如练习14所示。假设以下语句位于用户程序（客户端代码）中：`smart smartObject; superSmart superSmartObject;` 将以下语句标记为有效或无效。如果语句无效，请解释原因。(2, 3, 4)

client code:
`smart smartObject;`
`superSmart superSmartObject;`

- a. `int smart::sum()`
`{`
`    return x + y + z;`
`}`

- b. `smartObject.secret(); superSmartObject.z = 0;`

- c. `void superSmart::set(int a, int b, int c) {`
`    smart::set(a, b);`
`    z = c;`
`}`

- d. 假设以下语句位于用户程序中：
`smart.print();`

- e. 假设以下语句位于用户程序中：
`cout << superSmart.sum() << superSmart.z << endl;`

### 16. 假设练习14中的声明。(3, 4)

- a. 编写类 `smart` 默认构造函数的定义，使 `smart` 的实例变量初始化为0。

- b. 编写类 `superSmart` 默认构造函数的定义，使 `superSmart` 的实例变量初始化为0。

- c. 编写类 `smart` 的成员函数 `set` 的定义，使实例变量根据参数初始化。

- d. 编写类 `smart` 的成员函数 `sum` 的定义，使其返回实例变量之和。

- e. 编写类 `superSmart` 的成员函数 `manipulate` 的定义，使其返回 (x + y)^2，即返回 x 加 y 的 z 次幂。

### 17. 假设类 `two` 派生自类 `one`。为了避免多次包含这些类，包含这些类定义的头文件中使用哪些预处理器指令？请通过举例说明你的答案。(7)

### 18. 
- a. 类 `ifstream` 派生自哪个类？(7)

- b. 类 `ofstream` 派生自哪个类？(7)

### 19. 解释在私有继承中，基类的成员是如何被派生类继承的。(8)

### 20. 解释在保护继承中，基类的成员是如何被派生类继承的。(8)

### 21. 解释在公有继承中，基类的成员是如何被派生类继承的。(8)

### 22. 解释类的私有成员和保护成员之间的区别。(8)

### 23. 解释类的保护成员和公有成员之间的区别。(8)

