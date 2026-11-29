

具备可比较性，我们可以通过重载运算符来指定如何比较它们。

## 使用运算符重载实现自定义运算符功能

请记住，对参数或变量执行的任何操作都必须针对该特定类型进行定义。例如，以下内容：

- NumberContainer<int> A;
- NumberContainer<int> B;
- Max(A, B);

这将导致编译器错误，因为 >= 运算符未定义用于比较此类型的两个对象（该类型为 NumberContainer<int>）。不过，我们可以重载比较运算符 >= 来定义比较两个 NumberContainer 类型对象时的行为。请观察以下示例：

```cpp
#include <iostream>

template <typename T>
T Max(T A, T B)
{
     return A >= B ? A : B;
}
```

```cpp
template <typename T>
class NumberContainer
{
public:
     T GetData() { return data; }
     void SetData(T _data) { data = _data; }
     bool operator>=(NumberContainer<T>& right)
     {
          return ( data >= right.GetData() ) ? true : false;
     }
private:
     T data;
};

int main()
{
    NumberContainer<int> A;
    A.SetData(3);
    NumberContainer<int> B;
    B.SetData(4);
    std::cout << Max(A, B).GetData() << std::endl;

    system("pause");
}
```

在上述示例中，我们通过使用 operator 关键字重载 >= 运算符。运算符可以被视为一种特殊类型的函数。运算符与函数之间唯一的区别在于，函数以逗号分隔列表的形式在其括号中获取输入参数，而运算符不使用括号。二元运算符（获取两个输入的运算符）对运算符左侧紧邻和右侧紧邻的项目执行某些操作，例如比较运算符 >=。有些运算符仅作用于单个输入，例如前递增和后递增运算符。

我们重载 >= 运算符，指定返回类型为 bool。输入参数是使用运算符时 >= 右侧的对象。它必须是 NumberContainer<T> 类型，因为我们正在为 NumberContainer 类定义运算符重载。在函数中，我们使用三元运算符比较当前类的数据与运算符右侧对象的 GetData 返回值。当使用 >= 运算符比较两个 NumberContainer 类型对象时，左侧对象调用运算符重载函数，右侧对象被传入其中。在上述程序中，我们创建两个 NumberContainer<int> 类型的对象。我们调用 SetData 为它们的数据成员赋值。然后我们将 Max(A, B).GetData() 的结果打印到屏幕上。首先调用 Max，传入 A 和 B。控制流从 main 函数跳转到 Max 函数。在 Max 中，使用 >= 运算符比较 A 和 B。这会导致 A 的运算符重载函数被调用，因此控制流现在跳转到 A 的 operator>= 函数，将 B 按引用作为参数传入。在此函数中，A 的数据成员与 B 的 GetData 函数返回的结果进行比较。如果 A 的数据成员大于或等于 B 的 GetData 函数返回的值，则返回 true，否则返回 false。布尔结果返回到 Max 中的三元运算符，导致 Max 返回 A 或 B 中的一个。请记住，Max 不按引用获取其输入参数，因此它返回 A 或 B 的副本。控制流跳回 main 函数，在那里我们获取 Max 返回的结果（一个 NumberContainer<int> 类型的对象），并在其上调用 GetData，将其打印到屏幕上。上述程序的结果是：

![](img/a1b5599f48baeb859393ce93e4e978a5_166_0.png)

为了使 Max 函数更高效，我们可以将其签名更改为 T& Max(T& A, T& B)，按引用传递变量并按引用返回结果。这将避免创建输入 A 和 B 的副本，并确保返回的对象与传入的对象相同。

我们已学习如何通过将函数标记为模板函数来创建可接受任何参数类型的函数。我们还学习了如何创建可接受变量类型的模板类。我们了解到，一旦指定类型，就会创建函数或类的正确版本。我们还了解到，在其参数上使用比较运算符的模板函数仅应用于定义了该比较的类型。我们还了解到，如果特定类未定义比较，我们可以为该类重载该运算符，从而为该类类型定义比较。我们已对 NumberContainer 类这样做，为该类定义了 >= 运算符。既然我们理解了模板，现在准备好进入下一节：头文件！

## 头文件

到目前为止，我们只包含了已存在的头文件，例如 <iostream> 和 <string>。但我们可以创建自己的头文件，将代码隔离到其自己的区域中，并在需要时使用 #include 指令将其包含。这是一种常见的做法，在处理大型程序（如视频游戏）时非常有用。要创建新头文件，在解决方案资源管理器中，右键单击项目名称并选择 添加 -> 新建项。选择 头文件 (.h) 并将文件命名为 Character.h。现在 Character.h 将出现在解决方案资源管理器的 头文件 文件夹中。它将在 HelloWorldSource.cpp 选项卡旁边的自己的选项卡中打开。

![](img/a1b5599f48baeb859393ce93e4e978a5_167_0.png)

图 4.23：创建新头文件

我们将把 Character 类放入头文件中。不过，我们只会将声明放入头文件中。定义将放入它们自己的源 (.cpp) 文件中。这样可以使头文件保持整洁且易于阅读。要创建新源文件，在解决方案资源管理器中，右键单击项目名称并选择 添加 -> 新建项。选择 C++ 文件 (.cpp) 并将文件命名为 Character.cpp。

![](img/a1b5599f48baeb859393ce93e4e978a5_168_0.png)

图 4.24：创建源文件

在 .h 文件中，请注意 #pragma once 指令。这可确保如果该头文件被意外包含多次，编译器不会在包含它的文件中包含多个代码副本。

在 Character.h 文件中，我们将放置类的声明及其成员函数和变量。

```cpp
#pragma once
#include <string>
class Character
{
public:
    Character();
    Character(std::string name);
    Character(std::string name, int level, float power);
    ~Character();
    void SetName(std::string name);
    void SetLevel(int level);
    void SetPower(float power);
    std::string& GetName();
    int GetLevel();
    float GetPower();
    void SetAttributes(std::string name = "default name", int level = 1, float power = 0.f);
    void PrintAttributes();

private:
    std::string Name;
    int Level;
    float Power;
};
```

在 `Character.cpp` 中，我们将定义这些函数：

```cpp
#include <string>
#include <iostream>
#include "Character.h"

Character::Character()
{
    SetName("Unnamed");
    SetLevel(1);
    SetPower(10.0f);
}

Character::Character(std::string name)
{
    SetName(name);
    SetLevel(1);
    SetPower(10.f);
}

Character::Character(std::string name, int level, float power)
{
    SetAttributes(name, level, power);
}

Character::~Character()
{
    std::cout << "Destroying Character: " << Name << std::endl;
}

void Character::SetName(std::string name)
{
    Name = name;
}

void Character::SetLevel(int level)
{
    Level = level;
}

void Character::SetPower(float power)
{
    Power = power;
}

std::string& Character::GetName()
{
    return Name;
}

int Character::GetLevel()
{
    return Level;
}
```

