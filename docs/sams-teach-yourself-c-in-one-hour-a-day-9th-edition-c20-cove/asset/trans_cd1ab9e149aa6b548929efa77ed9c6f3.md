

```cpp
12:             cout << "Swims in lake" << endl;
13:         else
14:             cout << "Swims in sea" << endl;
15:         }
16:     };
17:
18: class Tuna: public Fish
19: {
20: public:
21:     Tuna()
22:     {
23:         isFreshWaterFish = false; // set protected member in base
24:     }
25: };
26:
27: class Carp: public Fish
28: {
29: public:
30:     Carp()
31:     {
32:         isFreshWaterFish = true;
33:     }
34: };
35:
36: int main()
37: {
38:     Carp myLunch;
39:     Tuna myDinner;
40:
41:     cout << "About my food" << endl;
42:
43:     cout << "Lunch: ";
44:     myLunch.Swim();
45:
46:     cout << "Dinner: ";
47:     myDinner.Swim();
48:
49:     // uncomment line below to see that protected members
50:     // are not accessible from outside the class hierarchy
51:     // myLunch.isFreshWaterFish = false;
52:
53:     return 0;
54: }
```

### 输出

### 分析

尽管清单 10.2 的输出与清单 10.1 的输出相同，但类 Fish（定义在第 3 至 16 行）中有许多根本性的变化。第一个也是最重要的变化是，布尔成员 Fish::isFreshWaterFish 现在是一个受保护属性，因此，它无法通过 main() 访问，如第 51 行所示。（如果取消注释，你会得到编译器错误。）尽管如此，Fish 的这个成员，带有访问说明符 protected，可从派生类 Tuna 和 Carp 访问，如第 23 行和第 32 行所示。这个小程序有效地演示了使用关键字 protected 来确保需要继承的基类属性受到保护，不会被类层次结构之外的代码访问。

这是面向对象编程的一个重要方面。你可以结合数据抽象和继承，确保派生类可以安全地继承基类属性，而这些属性不能被层次结构之外的任何人篡改。

## 基类初始化：向基类传递参数

如果基类包含一个在实例化时需要参数的重载构造函数，会怎样？在构造派生类时，如何实例化这样的基类？答案在于使用初始化列表，并通过派生类的构造函数调用适当的基类构造函数，如下面的代码所示：

```cpp
class Base
{
public:
    Base(int someNumber) // overloaded constructor
    {
        // Use someNumber
    }
};

class Derived: public Base
{
public:
    Derived() : Base(25) // instantiate Base with argument 25
    {
        // derived class constructor code
    }
};
```

这种机制在类 Fish 中非常有用，通过向 Fish 的构造函数提供一个布尔输入参数来初始化 Fish::isFreshWaterFish，这个基类 Fish 可以确保每个派生类都必须说明鱼是淡水鱼还是海水鱼，如清单 10.3 所示。

### 输入

### 清单 10.3 带初始化列表的派生类构造函数

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:protected:
6:bool isFreshWaterFish; // accessible only to derived classes
7:
8:public:
9:// Fish constructor
10:Fish(bool isFreshWater) : isFreshWaterFish(isFreshWater) {}
11:
12:void Swim()
13:{
14:if (isFreshWaterFish)
15:cout << "Swims in lake" << endl;
16:else
17:cout << "Swims in sea" << endl;
18:}
19:};
20:
21:class Tuna: public Fish
22:{
23:public:
24:Tuna(): Fish(false) {}
25:};
26:
27:class Carp: public Fish
28:{
29:public:
30:Carp(): Fish(true) {}
31:};
32:
33:int main()
34:{
35:Carp myLunch;
36:Tuna myDinner;
37:
38:cout << "About my food" << endl;
39:
40:cout << "Lunch: ";
41:myLunch.Swim();
42:
43:cout << "Dinner: ";
44:myDinner.Swim();
45:
46:return 0;
47:}
```

### 输出

关于我的食物
午餐：在湖中游泳
晚餐：在海中游泳

### 分析

Fish 现在有一个构造函数，它接受一个默认参数来初始化 Fish::isFreshWaterFish。因此，创建 Fish 对象的唯一方法是提供一个初始化受保护成员的参数。这样，类 Fish 确保受保护成员不包含随机值，特别是当派生类忘记设置它时。派生类 Tuna 和 Carp 现在被迫定义一个构造函数，用正确的参数（true 或 false，表示淡水或非淡水）实例化基类 Fish 的实例，如第 24 行和第 30 行所示。

### 注意

在清单 10.3 中，你会看到，布尔成员变量 Fish::isFreshWaterFish 从未被派生类直接访问，尽管它是受保护成员，因为该变量是通过 Fish 的构造函数设置的。

为确保最大安全性，如果派生类不需要访问基类属性，请记住将该属性标记为 private。因此，清单 10.3 的一个更优版本会将 Fish::isFreshWaterFish 设为 private，因为它仅由基类 Fish 使用。请参见清单 10.4。

## 派生类重写基类的方法

如果类 Derived 实现了与其继承的类 Base 中相同的函数，具有相同的返回值和签名，则它实际上重写了类 Base 中的方法，如下面的代码所示：

```cpp
class Base
{
public:
    void DoSomething()
    {
        // implementation code... Does something
    }
};
class Derived: public Base
{
public:
    void DoSomething()
    {
        // implementation code... Does something else
    }
};
```

因此，如果使用 `Derived` 的实例调用方法 `DoSomething()`，它将不会调用类 `Base` 中的功能。

如果类 `Tuna` 和 `Carp` 实现它们自己的 `Swim()` 方法，而该方法也存在于基类中作为 `Fish::Swim()`，那么对 `Swim` 的调用，如下面清单 10.3 摘录中的 `main()` 所示，将导致调用 `Tuna::Swim()` 的本地实现，这实际上会重写基类的 `Fish::Swim()` 方法：

```
36: Tuna myDinner;
// ...other lines
44: myDinner.Swim();
```

这由清单 10.4 演示。

### 输入

### 清单 10.4 派生类 `Tuna` 和 `Carp` 重写基类 `Fish` 中的方法 `Swim()`

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5:   private:
6:     bool isFreshWaterFish;
7:
8:   public:
9:     // Fish constructor
10:    Fish(bool isFreshWater) : isFreshWaterFish(isFreshWater) {}
11:
12:    void Swim()
13: {
14: if (isFreshWaterFish)
15: cout << "Swims in lake" << endl;
16: else
17: cout << "Swims in sea" << endl;
18: }
19: };
20:
21: class Tuna: public Fish
22: {
23: public:
24: Tuna(): Fish(false) {}
25:
26: void Swim()
27: {
28: cout << "Tuna swims real fast" << endl;
29: }
30: };
31:
32: class Carp: public Fish
33: {
34: public:
35: Carp(): Fish(true) {}
36:
37: void Swim()
38: {
39: cout << "Carp swims real slow" << endl;
40: }
41: };
42:
43: int main()
44: {
45: Carp myLunch;
46: Tuna myDinner;
47:
48: cout << "About my food" << endl;
49:
50: cout << "Lunch: ";
51: myLunch.Swim();
52:
53: cout << "Dinner: ";
54: myDinner.Swim();
55:
56: return 0;
57: }
```

### 输出

关于我的食物
午餐：鲤鱼游得很慢
晚餐：金枪鱼游得很快

### 分析

输出表明，第 51 行的 myLunch.Swim() 调用 Carp::Swim()，该函数定义在第 37 至 40 行。同样，第 54 行的 myDinner.Swim() 调用 Tuna::Swim()，该函数定义在第 26 至 29 行。换句话说，基类 Fish 中的 Fish::Swim() 实现（如第 12 至 18 行所示）被派生自 Fish 的类 Tuna 和 Carp 定义的相同函数 Swim() 所重写。调用 Fish::Swim() 的唯一方法是让 main() 使用作用域解析运算符 (::) 显式调用 Fish::Swim()，如本课后面所示。

## 调用基类的重写方法

在清单 10.4 中，你看到派生类 Tuna 通过实现其版本的函数来重写 Fish 中的 Swim() 函数的示例。基本上：

```
Tuna myDinner;
myDinner.Swim(); // will invoke Tuna::Swim()
```

如果你想通过 main() 调用清单 10.4 中的 Fish::Swim()，你需要以以下方式使用作用域解析运算符 (::)：

```
myDinner.Fish::Swim(); // invokes Fish::Swim() using instance of Tuna
```

紧随其后的清单 10.5 演示了使用派生类实例调用基类成员的过程。

## 在派生类中调用基类的方法

通常，Fish::Swim() 将包含适用于所有鱼（包括金枪鱼和鲤鱼）的通用游泳实现。如果你在 Tuna::Swim() 和 Carp::Swim() 中的专用实现需要重用基类的通用实现 Fish::Swim()，你需要使用作用域解析运算符 (::)，如下面的代码所示：

```cpp
class Carp: public Fish
{
public:
Carp(): Fish(true) {}

void Swim()
{
cout << "Carp swims real slow" << endl;
Fish::Swim(); // invoke base class function using operator::
```

