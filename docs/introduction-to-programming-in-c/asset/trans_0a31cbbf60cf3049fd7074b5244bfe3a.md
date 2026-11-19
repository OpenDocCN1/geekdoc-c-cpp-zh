
每种可在 C++ 中使用的原始字段类型各一个，包括 int、double、char 和 char*。

同样，cout 是 ostream 类的一个对象。我们之前只见过与 cout 对象一起使用的运算符 <<。<< 运算符也由针对每个可显示的原始字段的一系列运算符重载组成。此外，ostream 类可用于为定义的 C++ 类对象提供程序员编写的运算符重载。（有关更多信息，请参见第 19 章“模板类”。）

## 学生练习

- 1. 扩展本章中 OrderedPair 类的定义，以包含一个重载构造函数的定义，该构造函数接受 OrderedPair 对象的每个坐标值作为其输入参数。此外，还要包含 OrderedPair 对象的拷贝构造函数的定义。

- 2. 在 C++ 程序中，声明以下 OrderedPair 对象：OrderedPair A 的坐标为 (0, 0)；OrderedPair B 的坐标为 (2, 3)；OrderedPair C 的坐标为 (5, 7)。接下来，程序计算并显示每对点之间的所有三个距离。然后，程序声明一个与 OrderedPair B 具有相同坐标的 OrderedPair D。接着，程序将两个单位加到 OrderedPair B 的 x 和 y 坐标中。最后，程序计算并显示 OrderedPair 对象 B 和 D 之间的距离。

- 3. 编写一个小型 C++ 程序，实例化两个 **OrderedPair** 对象并将其坐标更新为以下值：**OrderedPair A** (3.1, 4.2) 和 **OrderedPair B** (2.7, 5.3)。此外，程序将查找并显示两个 **OrderedPair** 对象之间的距离。

- 4. 增强问题 2 中的程序，以接受用户输入的两个 **OrderedPair** 对象的坐标。程序将允许用户输入任意多对 **OrderedPair** 坐标，并计算并显示每对点之间的距离。

## 第 13 章

### C++ 类方法和运算符的重载

在您之前的编程经验中，可能未曾见过重载函数，因为重载的概念对 C++ 而言是新的。C++ 中有两种功能可以进行重载。一种是类的方法，它是函数概念的扩展。在第 9 章“定义和使用函数”中，我们了解到函数签名由三部分组成：名称、返回类型和参数列表。类的方法也是如此。我们还了解到，多个函数可以共享同一名称，但它们彼此不同，因为它们可能具有不同数量或类型的参数，或者可能具有不同的返回类型。多个具有相同方法名称的方法也是如此。另一种功能是运算符重载。附录 A“运算符优先级和结合性”中列出了所有 C++ 运算符，并简要描述了它们在 C++ 语言中定义执行的操作。其中许多运算符可以接收新的操作定义，用于对其类的对象执行这些操作。如本章所示，关键字 operator 的特殊用法将允许我们定义方法，为类对象之间的交互中指定运算符提供新的（或重载的）操作。

### 13.1 为类定义重载方法

为了说明，在本节中，我们将向上一章中定义的 FirstClass 类添加另一个方法，该方法将向类的数据成员 nr 添加一个值，如下所示。该方法的名称将是 addNr，并且将有两个共享此名称的独立方法。第一个方法将接受一个 int 参数，其值将添加到数据成员中。第二个方法不接受任何参数，它将向数据成员添加 1，如下面的更新类定义所示。两种方法的返回类型均为 void。

```
class FirstClass {
  public:
    FirstClass() { nr = 0; }
    FirstClass(int x) { nr = x; }
    void putNr(int x) { nr = x; }
    int getNr() { return nr; }
    void addNr(int x) { nr += x; }
    void addNr() { ++nr; }
  private:
    int nr;
};
```

从其代码中可以看到，第一个 addNr 方法将用户提供的 int 参数值添加到数据成员 nr 保留的值中，而第二个 addNr 方法只是递增该数据成员。下面的 main() 函数说明了这两种方法的用法，先使用第一个签名，然后使用第二个。

```
int main() {
  FirstClass A;
  A.putNr(5);
  cout << "Value of nr data member in A object is "
       << A.getNr() << endl;
  A.addNr(4); // Use first signature of method
  cout << "Value of nr data member in A object is "
       << A.getNr() << endl;
  A.addNr(); // Use second signature of method
  cout << "Value of nr data member in A object is "
       << A.getNr() << endl;
  return EXIT_SUCCESS;
}
```

此 main() 中 cout 语句的输出如下所示。

```
Value of nr data member in A object is 5
Value of nr data member in A object is 9
Value of nr data member in A object is 10
```

### 13.2 基本运算符重载

在 C++ 中，能够为与类对象的算术处理或其他处理相关的运算符提供定义是非常可取的。运算符重载的目的是在运算符与类对象一起使用时赋予其新含义。然而，我们将看到，使用运算符的语法仍然相同。此外，运算符优先级保持不变。例如，在基础类 FirstClass 中，可能需要重新定义算术运算符 + 在应用于该类对象时的含义。

最初，我们可以考虑为该类重新定义加法运算符的替代方案，即定义一个类方法来执行加法。这样的方法将简单地返回两个类对象的数据成员之和。例如，该方法可以在类定义中完全定义为

```
int addOperation(FirstClass& x)
{ return nr + x.nr; }
```

示例程序可以使用类的重载构造函数实例化两个 FirstClass 对象，为这些对象的数据成员提供初始值。随后，可以使用 addOperation 方法来提供两个对象的两个数据成员之和，如下面的 main 示例所示。

```
int main() {
    FirstClass A(3), B(5);
    cout << "Sum of the data members of two objects is "
    << A.addOperation(B) << endl;
    return EXIT_SUCCESS;
}
```

如您所见，如果 addOperation 方法是提供两个可加对象相加的唯一方法，那么使用它会变得非常繁琐。因此，C++ 提出了一种替代方案，即在特定类的定义中重载加号 (+) 运算符的含义。当类的方法使用关键字 operator 并紧随其后的加号 (+) 来定义其名称时，就会提供加号运算符的这种重载定义。因此，新方法的名称为 operator+。该方法定义如下：

```
int operator+(FirstClass& x)
{ return this->nr + x.nr; }
```

上面的示例 main 函数可以重写如下，使用加法运算符重载的这一新定义。

```
int main() {
    FirstClass A(3), B(5);
    cout << "Sum of the nr data members of two objects is "
    << A + B << endl;
    return EXIT_SUCCESS;
}
```

在本示例中编写的表达式 A + B 中，对象 A 和 B 之间的加号 (+) 仅适用于 FirstClass 类的对象，因为它使用了其运算符重载提供的新定义。如果 main 函数还包括 int 变量 c 和 d 的定义和初始化（如下面的示例所示），则涉及这些变量的后续加法表达式不会调用 FirstClass
