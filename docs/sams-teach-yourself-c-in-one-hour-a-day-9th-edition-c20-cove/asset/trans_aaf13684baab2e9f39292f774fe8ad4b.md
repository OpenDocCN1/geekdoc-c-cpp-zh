

```
26: {
27:     Human firstMan;
28:     firstMan.SetAge(35);
29:
30:     Human firstWoman;
31:     firstWoman.SetAge(22);
32:
33:     cout << "Age of firstMan " << firstMan.GetAge() << endl;
34:     cout << "Age of firstWoman " << firstWoman.GetAge() << endl;
35:
36:     return 0;
37: }
```

## 输出

Age of firstMan 33
Age of firstWoman 22

## 分析

注意第16行中的公共方法 `Human::GetAge()`。由于私有整数 `Human::age` 中包含的实际年龄不可直接访问，外部用户查询类 `Human` 对象的属性 `age` 的唯一途径是通过方法 `GetAge()`。因此，`Human::age` 中保存的实际年龄对外部世界进行了抽象。确实，我们的 `Human` 会撒谎说自己的年龄，`GetAge()` 会为所有年龄超过30岁的人返回一个减小的值，如第18至21行所示。

抽象是面向对象语言中的一个重要概念。它使程序员能够决定类的哪些属性只需为类及其成员所知，而类外部的任何人（除了声明为其"友元"的那些人）都无法访问。

## 构造函数

`构造函数` 是在类实例化期间调用以构建对象的特殊函数（或方法）。与函数一样，构造函数也可以重载。

### 声明和实现构造函数

构造函数是一个特殊函数，它使用类名并不返回值。因此，类 `Human` 将有一个像这样声明的构造函数：

```
class Human
{
public:
    Human(); // declaration of a constructor
};
```

此构造函数可以在类内部内联实现，也可以在类声明外部实现。类内部的实现（也称为定义）如下所示：

```
class Human
{
public:
    Human()
    {
        // constructor code here
    }
};
```

一种允许在类声明之外定义构造函数的变体如下所示：

```
class Human
{
public:
    Human(); // constructor declaration
};

// constructor implementation (definition)
Human::Human()
{
    // constructor code here
}
```

### 注意

> `::` 被称为作用域解析运算符。例如，`Human::dateOfBirth` 指的是在类 `Human` 作用域内声明的变量 `dateOfBirth`。请注意，`::dateOfBirth` 指的是全局作用域中另一个同名变量 `dateOfBirth`。

### 何时以及如何使用构造函数

构造函数在对象创建期间始终被调用，即在构建类的实例时。这使得构造函数成为初始化类成员变量（如整数、指针等）到你选择的值的完美位置。请再次查看清单9.2。请注意，如果你忘记使用 `setAge()`，整数变量 `Human::age` 可能包含未知值，因为该变量未被初始化。（尝试注释掉第28行和第31行。）清单9.3使用构造函数实现了类 `Human` 的一个更好版本，其中变量 `age` 已被初始化。

### 输入

### 清单9.3 使用构造函数初始化类成员变量

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6: private:
7: string name;
8: int age;
9:
10: public:
11: Human() // constructor
12: {
13: age = 1; // initialization
14: cout << "Constructed an instance of class Human" << endl;
15: }
16:
17: void SetName (string humansName)
18: {
19: name = humansName;
20: }
21:
22: void SetAge(int humansAge)
23: {
24: age = humansAge;
25: }
26:
27: void IntroduceSelf()
28: {
29: cout << "I am " + name << " and am ";
30: cout << age << " years old" << endl;
31: }
32: };
33:
34: int main()
35: {
36: Human firstWoman;
37: firstWoman.SetName("Eve");
38: firstWoman.SetAge (28);
39:
40: firstWoman.IntroduceSelf();
41: }
```

### 输出

Constructed an instance of class Human
I am Eve and am 28 years old

### 分析

在输出中，你会看到一行指示对象构造的内容。现在，请查看在第34至41行中定义的 `main()`。你会看到，输出的第一行是由第36行中创建（构建）的对象 `firstWoman` 产生的。第11至15行中的构造函数 `Human::Human()` 包含 `cout` 语句，这有助于产生此输出。请注意，构造函数将整数 `age` 初始化为零。如果你在新构建的对象上忘记使用 `SetAge()`，你可以放心，构造函数将确保变量 `age` 中包含的值不是随机整数，而是确定的1。

### 注意

> 不带参数调用的构造函数称为 **默认构造函数**。编程默认构造函数是可选的。
> 
> 如果你不编程任何构造函数，如清单9.1所示，编译器会为你创建一个。（它会构建成员属性，但不会将 `int` 等旧式平凡数据类型初始化为任何特定值。）

## 重载构造函数

构造函数可以像函数一样重载。因此，你可以编写一个要求 `Human` 在实例化时以名称作为参数的构造函数，例如：

```
class Human
{
public:
    Human()
    {
        // default constructor code here
    }

    Human(string humansName)
    {
        // overloaded constructor code here
    }
};
```

清单9.4演示了在创建类 `Human` 对象时应用重载构造函数，并在构造时提供名称。

### 输入

### 清单9.4 具有多个构造函数的 Human 类

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3: 
4: class Human
5: {
6: private:
7: string name;
8: int age;
9: 
10: public:
11: Human() // default constructor
12: {
13: age = 0; // initialized to ensure no junk value
14: cout << "Default constructor: name and age not set" << endl;
15: }
16: 
17: Human(string humansName, int humansAge) // overloaded
18: {
19: name = humansName;
20: age = humansAge;
21: cout << "Overloaded constructor creates ";
22: cout << name << " of " << age << " years" << endl;
23: }
24: };
25: 
26: int main()
27: {
28: Human firstMan; // use default constructor
29: Human firstWoman("Eve", 20); // use overloaded constructor
30: }
```

### 输出

Default constructor: name and age not set
Overloaded constructor creates Eve of 20 years

### 分析

第26至30行中的 `main()` 非常简洁，创建了类 `Human` 的两个实例。`firstMan` 使用默认构造函数，而 `firstWoman` 使用重载构造函数，该构造函数在实例化时提供名称和年龄。输出仅是对象构造的结果！你可能会意识到，如果类 `Human` 选择不支持默认构造函数，`main()` 将别无选择，只能使用重载构造函数来构建 `Human` 的每个对象，该构造函数将名称和年龄作为先决条件——这使得在不提供名称或年龄的情况下创建人类变得不可能。

> **提示**
> 
> 你可以选择不实现默认构造函数，以强制对象实例化使用重载构造函数所需的参数，如下一节所述。

## 没有默认构造函数的类

在清单9.5中，了解没有默认构造函数的类 `Human` 如何强制将名称和年龄作为实例化对象的先决条件。

### 输入

### 清单9.5 具有重载构造函数且无默认构造函数的类

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6:   private:
7:     string name;
8:     int age;
9:
10:   public:
11:     Human(string humansName, int humansAge)
12:     {
13:       name = humansName;
14:       age = humansAge;
15:       cout << "Overloaded constructor creates " << name;
16:       cout << " of age " << age << endl;
17:     }
18:
19:     void IntroduceSelf()
20:     {
21:       cout << "I am " << name << " and am ";
22:       cout << age << " years old" << endl;
23:     }
24: };
```

