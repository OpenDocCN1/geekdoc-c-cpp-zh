

## 使用点运算符 (.) 访问成员

人类的一个例子是亚当——一名男性，1991 年出生于加利福尼亚州。你可以创建一个名为 `firstMan` 的实例，如下所示：

```
Human firstMan; // an instance i.e. object of Human
```

就像类 `Human` 的每个实例一样，`firstMan` 具有诸如 `dateOfBirth` 之类的属性，可以使用点运算符 (.) 访问：

```
firstMan.dateOfBirth = "1991";
```

这是因为属性 `dateOfBirth` 属于类 `Human`；它是其蓝图的一部分，如类声明所示。只有在对象被实例化后，该属性才在现实中存在——也就是说，在运行时。点运算符 (.) 帮助你访问对象的属性。方法（例如 `IntroduceSelf()`）也是如此：

```
firstMan.IntroduceSelf();
```

如果你有一个指向类 `Human` 实例的指针 `firstWoman`，你可以使用指针运算符 (->) 访问成员（如下一节所述），或者使用间接运算符 (*) 在点运算符之后引用对象：

```
Human* firstWoman = new Human();
firstWoman->IntroduceSelf(); // same as (*firstWoman).IntroduceSelf();
```

### 注意

> 命名约定继续适用。类名和成员函数使用 Pascal 命名法声明（例如，`IntroduceSelf()`）。类成员属性使用 camel 命名法（例如，`dateOfBirth`）。

> 当你实例化类的对象时，你会声明一个带有该类类型的变量。因此，你使用 camel 命名法，这与你迄今为止用于变量名的命名法一致（例如，`firstMan`）。

## 使用指针运算符 (->) 访问成员

如果对象已使用 `new` 在自由存储区上实例化，或者你有一个指向对象的指针，则使用指针运算符 (->) 访问成员属性和函数：

```
Human* firstWoman = new Human();
firstWoman->dateOfBirth = "1993";
firstWoman->IntroduceSelf();
delete firstWoman;
```

清单 9.1 展示了类 `Human` 的可编译形式，其中包含新关键字 `public:`。

## 清单 9.1 可编译的类 Human

### 输入

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
5: {
6: public:
7: string name;
8: int age;
9:
10: void IntroduceSelf()
11: {
12: cout << "I am " + name << " and am ";
13: cout << age << " years old" << endl;
14: }
15: };
16:
17: int main()
18: {
19: // An object of class Human with attribute name as "Adam"
20: Human firstMan;
21: firstMan.name = "Adam";
22: firstMan.age = 30;
23:
24: // An object of class Human with attribute name as "Eve"
25: Human firstWoman;
26: firstWoman.name = "Eve";
27: firstWoman.age = 28;
28:
29: firstMan.IntroduceSelf();
30: firstWoman.IntroduceSelf();
31: }
```

### 输出

我是亚当，30 岁
我是夏娃，28 岁

### 分析

第 4 到 15 行演示了基本的 C++ 类 Human。请注意类 Human 的结构以及该类在 main() 中的使用方式。该类包含两个成员变量：第 7 行的类型为 `string` 的 `name` 和第 8 行的类型为 `int` 的 `age`。它还包含第 10 到 14 行的函数（也称为方法）`IntroduceSelf()`。`main()` 中的第 20 行和第 25 行分别实例化了类 `Human` 的两个对象，名为 `firstMan` 和 `firstWoman`。在这些对象实例化之后的行中，通过使用点运算符设置对象 `firstMan` 和 `firstWoman` 的成员变量。请注意，第 29 行和第 30 行在两个对象上调用相同的 `IntroduceSelf()`，以在输出中创建两个不同的行。从某种意义上说，该程序演示了对象 `firstMan` 和 `firstWoman` 如何是由类 `Human` 定义的抽象类型的独特且各自不同的现实世界代表。

你注意到第 6 行的关键字 `public` 了吗？是时候学习那些帮助你保护类中应对使用者隐藏的属性的特性了。

## 关键字 `public` 和 `private`

信息可以分为至少两类：你不介意让 `public` 知道的数据和属于 `private` 的数据。性别是大多数人可能不介意分享的信息的一个例子。然而，收入可能是一件私事。

C++ 允许你将类属性和方法建模为 public 或 private。公有类成员可以由任何持有该类对象的人使用。私有类成员只能在类内部（或其“友元”）中使用。C++ 关键字 `public` 和 `private` 帮助你作为类的设计者决定类的哪些部分可以从外部调用——例如，从 `main()`——哪些部分不能。

将属性或方法标记为 `private` 的能力对你作为程序员有什么优势？请考虑类 `Human` 的声明，特别是成员属性 `age`：

```
class Human
{
private:
    // Private member data:
    int age;
    string name;

public:
    int GetAge()
    {
        return age;
    }

    void SetAge(int humansAge)
    {
        age = humansAge;
    }

    // ...Other members and declarations
};
```

假设有一个名为 `eve` 的 `Human` 实例：

```
Human eve;
```

当此实例的用户尝试访问成员 `age` 时：

```
cout << eve.age; // compile error
```

该用户会得到类似于 "Error: `Human::age`—cannot access private member declared in class `Human`" 的编译错误。了解 `age` 的唯一允许方式是通过类 `Human` 提供的公有方法 `GetAge()` 来请求它，该方法以类程序员认为适合共享 `age` 的方式实现：

```
cout << eve.GetAge(); // OK
```

`GetAge()` 让类 `Human` 的程序员有机会知道何时正在查询 `age`，并以合适的方式共享它。换句话说，C++ 允许类控制它想要暴露哪些属性以及如何暴露它们。如果类 `Human` 没有实现 `GetAge()` 公有成员方法，那么该类将实际上确保用户根本无法查询 `age`。本课后面将解释的情况中，此功能可能很有用。

请注意，`Human::age` 也不能直接赋值：

```
eve.age = 22; // compile error
```

设置年龄的唯一允许方式是通过方法 `SetAge()`：

```
eve.SetAge(22); // OK
```

这有许多优势。`SetAge()` 的当前实现除了直接设置成员变量 `Human::age` 之外什么也不做。但是，你可以使用 `SetAge()` 来验证正在设置的 `age` 既非零也不是负数，从而验证外部输入：

```
class Human
{
private:
    int age;

public:
    void SetAge(int humansAge)
    {
        if (humansAge > 0)
            age = humansAge;
    }
};
```

因此，C++ 使类的设计者能够控制类的数据属性如何被访问和操作。

## 通过关键字 `private` 抽象数据

C++ 使你能够通过关键字 `private` 决定哪些信息对外部世界不可访问（即在类外不可用）。同时，它允许你通过声明为 `public` 的方法来控制对甚至声明为 `private` 的信息的访问。因此，你的类实现可以抽象出类外部的类和函数不需要访问的成员信息。

回到与 `Human::age` 作为私有成员相关的示例，你知道即使在现实中，许多人也不喜欢透露自己的真实年龄。如果要求类 `Human` 报告比当前年龄小两岁的年龄，它可以通过公有函数 `getAge()` 轻松实现，该函数使用 `Human::age` 参数，将其减去两，并提供结果，如清单 9.2 所示。

## 清单 9.2 将真实 `age` 对用户抽象并报告较年轻 `age` 的类 `Human` 模型

### 输入

```
0: #include <iostream>
1: using namespace std;
2:
3: class Human
4: {
5: private:
6: // Private member data:
7: int age;
8:
9: public:
10: void SetAge(int inputAge)
11: {
12: age = inputAge;
13: }
14:
15: // Human lies about his / her age (if over 30)
16: int GetAge()
17: {
18: if (age > 30)
19: return (age - 2);
20: else
21: return age;
22: }
23: };
24:
25: int main()
```

