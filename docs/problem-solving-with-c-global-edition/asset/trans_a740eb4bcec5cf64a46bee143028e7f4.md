

所有人都是会死的。
亚里士多德是人。
因此，亚里士多德是会死的。
所有的X都是Y。
Z是一个X。
因此，Z是Y。
所有的猫都很淘气。
加菲猫是一只猫。
因此，加菲猫很淘气。

## 三段论简短教程

### 简介

本章讨论C++模板。模板允许你定义带有类型名称参数的函数和类。这将使你能够设计可用于不同类型参数的函数，并定义比本章之前所见的类更通用的类。

### 先修知识

第17.1节使用了第2至第5章以及第7章的第7.1、7.2和7.3节的内容。它不涉及任何关于类的内容。第17.2节使用了第2至第7章以及第10至第12章的内容。

### 17.1 用于算法抽象的模板

我们之前的许多C++函数定义都有一个底层算法，该算法比我们在函数定义中给出的算法要通用得多。例如，考虑函数swap_values，我们在第5章中首次讨论过它。供参考，我们现在重复该函数定义：

```
void swap_values(int& variable1, int& variable2)
{
    int temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

请注意，函数swap_values仅适用于类型为int的变量。然而，函数体中给出的算法同样可以用于交换两个类型为char的变量的值。如果我们还想将函数swap_values用于类型为char的变量，可以通过添加以下定义来重载函数名：

```
void swap_values(char& variable1, char& variable2)
{
    char temp;

    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

但是，swap_values函数的这两个定义在效率和令人满意方面都有问题：它们几乎完全相同。唯一的区别是，一个定义在三个地方使用类型int，而另一个在相同的三个地方使用类型char。如果继续这样做，如果我们希望函数swap_values适用于类型为double的变量对，我们将不得不编写第三个几乎完全相同的函数定义。如果我们想将swap_values应用于更多类型，几乎完全相同的函数定义数量将更多。这将需要大量输入，并会用大量看起来相同的定义使我们的代码变得杂乱。我们应该能够说，以下函数定义适用于任何类型的变量：

```
void swap_values(Type_Of_The_Variables& variable1,
                 Type_Of_The_Variables& variable2)
{
    Type_Of_The_Variables temp;

    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

正如我们将看到的，这样的事情是可能的。我们可以定义一个适用于所有类型变量的函数，尽管语法与上面展示的略有不同。该语法在下一小节中描述。

#### 函数模板

显示17.1展示了函数swap_values的C++模板。这个函数模板允许你交换任何两个变量的值，无论类型如何，只要这两个变量具有相同的类型。定义和函数声明以以下行开始：

```
template<class T>
```

这通常被称为模板前缀，它告诉编译器，随后的定义或函数声明是一个模板，并且T是一个类型参数。在此上下文中，单词*class*实际上意味着*type*。¹正如我们将看到的，类型参数T可以被任何类型替代，无论该类型是类还是非类。在函数定义体中，类型参数T的使用方式与任何其他类型相同

函数模板定义实际上是一个大型函数定义集合。对于显示17.1中所示的`swap_values`函数模板，实际上每个可能的类型名称都有一个函数定义。这些定义中的每一个都是通过将类型参数T替换为类型名称来获得的。例如，以下函数定义是通过将T替换为类型名称*double*获得的：

```
void swap_values(double& variable1, double& variable2)
{
   double temp;

   temp = variable1;
   variable1 = variable2;
   variable2 = temp;
}
```

模板重载了函数名

`swap_values`的另一个定义是通过在函数模板中将类型参数T替换为类型名称*int*获得的。还有一个定义是通过将类型参数T替换为*char*获得的。显示17.1中所示的单个函数模板重载了函数名`swap_values`，以便每个可能的类型都有一个略有不同的函数定义。

编译器不会为函数名`swap_values`的每个可能类型字面生成定义，但它的行为将完全像是生成了所有这些函数定义一样。对于你使用模板的每个不同类型，都会生成一个单独的定义，但不会为你未使用的任何类型生成。无论你为某个类型使用模板多少次，都只会为该单一类型生成一个定义。请注意，函数`swap_values`在显示17.1中被调用了两次：一次参数类型为*int*，另一次参数类型为*char*。

考虑显示17.1中的以下函数调用：

```
swap_values(integer1, integer2);
```

当C++编译器到达这个函数调用时，它会注意到参数的类型——在此情况下为*int*——然后它使用模板生成一个函数定义，将类型参数T替换为类型名称*int*。同样，当编译器看到函数调用

```
swap_values(symbol1, symbol2);
```

¹ 实际上，ANSI标准规定你可以在模板前缀中使用关键字*typename*来代替*class*。尽管我们同意使用*typename*比使用*class*更合理，但使用*class*是一个根深蒂固的传统，因此我们使用*class*以与大多数其他程序员和作者保持一致。

#### 显示17.1 一个函数模板

```
//Program to demonstrate a function template.
#include <iostream>
using namespace std;
//Interchanges the values of variable1 and variable2.
template<class T>
void swap(T& variable1, T& variable2)
{
    T temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
int main()
{
    int integer1 = 1, integer2 = 2;
    cout << "Original integer values are "
         << integer1 << " " << integer2 << endl;
    swap(integer1, integer2);
    cout << "Swapped integer values are "
         << integer1 << " " << integer2 << endl;
    char symbol1 = 'A', symbol2 = 'B';
    cout << "Original character values are "
         << symbol1 << " " << symbol2 << endl;
    swap(symbol1, symbol2);
    cout << "Swapped character values are "
         << symbol1 << " " << symbol2 << endl;
    return 0;
}
```

#### 输出

原始整数值为 1 2
交换后的整数值为 2 1
原始字符值为 A B
交换后的字符值为 B A

它会注意到参数的类型——在此情况下为char——然后它使用模板生成一个函数定义，将类型参数T替换为类型名称char。
请注意，当你调用用函数模板定义的函数时，不需要做任何特殊的事情；你调用它就像调用任何其他函数一样。编译器完成所有从函数模板生成函数定义的工作。

> 调用函数模板

请注意，在显示17.1中，我们将函数模板定义放在程序主体之前，并且没有使用模板函数声明。函数模板可以有函数声明，就像普通函数一样。你可能（也可能不能）能够将函数模板的函数声明和定义放置与普通函数声明和定义相同的位置。但是，许多编译器不支持模板函数声明，也不支持模板函数的单独编译。当这些受到支持时，细节可能会很混乱，并且可能因编译器而异。你最安全的策略是不使用模板函数声明，并确保函数模板定义出现在使用它的同一文件中，并且出现在函数模板被使用之前。

我们说过，函数模板定义应该出现在使用模板函数的同一文件中（即，具有模板函数调用的同一文件中）。但是，函数模板定义可以通过#include指令出现。你可以在一个文件中提供函数模板定义，然后在使用模板函数的文件中#include该文件。这是最清晰、最安全的一般策略。但是，即使这样在某些编译器上也可能不起作用。如果不起作用，请咨询当地专家。

尽管我们在代码中不会使用模板函数声明，但我们将描述它们并给出示例，以便那些编译器支持使用这些函数声明的读者受益。

在显示17.1的函数模板中，我们使用字母T作为类型的参数。这是传统做法，但C++语言不要求这样做。类型参数可以是任何标识符（关键字除外）。T是类型参数的一个好名称，但有时其他名称可能效果更好。例如，显示17.1中给出的swap_values函数模板等效于以下内容：

```
template<class VariableType>
void swap_values(VariableType& variable1,
                 VariableType& variable2)
{
    VariableType temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

多个类型参数

有可能拥有多个类型参数的函数模板。例如，带有名为T1和T2的两个类型参数的函数模板将以以下内容开始：

```
template<class T1, class T2>
```

