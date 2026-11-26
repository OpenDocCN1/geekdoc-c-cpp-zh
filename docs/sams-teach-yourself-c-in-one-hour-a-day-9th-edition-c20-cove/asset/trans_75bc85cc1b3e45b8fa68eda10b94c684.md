

```
11:     : value1(val1), value2(val2) ()
12:
13:     // Accessor functions
14:     const T1& GetFirstValue() const;
15:     const T2& GetSecondValue() const;
16: };
17:
18:     // specialization of HoldsPair for types int & int here
19:     template<> class HoldsPair<int, int>
20:     {
21:     private:
22:         int value1;
23:         int value2;
24:         string strFun;
25:     public:
26:         HoldsPair(const int& val1, const int& val2) // constructor
27:         : value1(val1), value2(val2) ()
28:
29:         const int & GetFirstValue() const
30:         {
31:             cout << "Returning integer " << value1 << endl;
32:             return value1;
33:         }
34: };
35:
36:     int main()
37:     {
38:         HoldsPair<int, int> pairInt(222, 333);
39:         pairInt.GetFirstValue();
40:
41:         return 0;
42: }
```

## 输出

Returning integer 222

## 分析

当你将清单 14.4 中类 HoldsPair 的行为与本清单中类的行为进行比较时，你会发现模板的行为显著不同。事实上，函数 GetFirstValue() 在 HoldsPair<int, int> 的模板实例化中已被修改，以同时显示该值。仔细查看第 18 至 34 行的特化代码会发现，此版本在第 24 行还声明了一个 string 成员——该成员在第 3 至 16 行的原始模板定义 HoldsPair<> 中缺失。事实上，原始模板定义甚至未提供访问器函数 getFirstValue() 和 getSecondValue() 的实现，程序仍可编译。这是因为编译器只需考虑 <int, int> 的模板实例化——而你为其提供了足够完整的特化实现。因此，此示例不仅演示了模板特化，还展示了编译器如何根据使用情况考虑甚至忽略模板代码。

## 模板类和静态成员

你已了解，模板中的代码仅在被使用时才对编译器存在，否则不存在。那么，静态成员属性在模板类中如何工作呢？你在第 9 课中了解到，将类成员声明为 static 会导致该成员在类的所有实例之间共享。模板类也是类似的情况，只不过静态成员在具有相同模板实例化的模板类的所有对象之间共享。因此，模板类中的静态成员 x 在实例化为 int 的类的所有实例中都是静态的。同样，另一个 x 实例在专门化为 double 的类的所有实例中也是静态的，与 int 的其他模板实例化无关。换句话说，你可以将其可视化为编译器在模板类中创建两个版本的静态成员变量：用于 int 模板实例化的 X int 和用于 double 模板实例化的 X double。清单 14.6 演示了这一点。

## 输入

## 清单 14.6 静态变量对模板类及其实例的影响

```
0: #include <iostream>
1: using namespace std;
2:
3: template <typename T>
4: class TestStatic
5: {
6: public:
7: static T staticVal;
8: };
9:
10: // static member initialization
11: template<typename T> T TestStatic<T>::staticVal;
12:
13: int main()
14: {
15: TestStatic<int> intInstance;
16: cout << "Setting staticVal for intInstance to 2021" << endl;
17: intInstance.staticVal = 2021;
18:
19: TestStatic<double> dbInstance;
20: cout << "Setting staticVal for dbInstance to 1011.022" << endl;
21: dbInstance.staticVal = 1011.022;
22:
23: cout << "intInstance.staticVal = " << intInstance.staticVal << endl;
24: cout << "dbInstance.staticVal = " << dbInstance.staticVal << endl;
25:
26: return 0;
27: }
```

## 输出

Setting staticVal for intInstance to 2021
Setting staticVal for dbInstance to 1011.022
intInstance.staticVal = 2021
dbInstance.staticVal = 1011.022

## 分析

在第 17 行和第 21 行，你分别为模板的 int 类型和 double 类型实例化设置了成员 staticVal。输出表明，编译器已在两个不同的静态成员中存储了两个不同的值，尽管它们都称为 staticVal。因此，编译器确保了特定类型的模板类实例化中静态变量的行为保持不变。

## 注意

> 请注意清单 14.6 第 11 行中模板类的静态成员实例化语法：
> template<typename T> T TestStatic<T>::staticVal;

## 变量模板

假设你想编写一个泛型函数来添加两个值。模板函数 Sum() 正好可以实现这一点：

```
template <typename T1, typename T2, typename T3>
void Sum(T1& result, T2 num1, T3 num2)
{
    result = num1 + num2;
    return;
}
```

这个函数很简单。但是，如果你需要编写一个能够添加任意数量值（每个值作为参数传递）的单个函数，则在定义此类函数时需要使用变量模板（也称为可变参数模板）。C++ 自 C++14 起就支持变量模板。清单 14.7 演示了在定义此类函数时使用变量模板。

## 输入

## 清单 14.7 使用可变参数模板演示可变参数的函数

```
0: #include <iostream>
1: using namespace std;
2:
3: template <typename Res, typename ValType>
4: void Sum(Res& result, ValType& val)
5: {
6:   result = result + val;
7: }
8:
9: template <typename Res, typename First, typename... Rest>
10: void Sum(Res& result, First val1, Rest... valN)
11: {
12:   result = result + val1;
13:   return Sum(result, valN...);
14: }
15:
16: int main()
17: {
18:   double dResult = 0;
19:   Sum (dResult, 3.14, 4.56, 1.1111);
20:   cout << "dResult = " << dResult << endl;
21:
22:   string strResult;
23:   Sum (strResult, "Hello ", "World");
24:   cout << "strResult = " << strResult.c_str() << endl;
25:
26:   return 0;
27: }
```

## 输出

dResult = 8.8111
strResult = Hello World

## 分析

此示例说明，你使用变量模板定义的函数 `Sum()` 不仅处理了完全不同的参数类型（如第 19 行和第 23 行所示），还处理了可变数量的参数。第 19 行调用的 `Sum()` 使用四个参数，而第 23 行调用的 `Sum()` 使用三个参数，其中一个是 `std::string`，其余两个是 `const char*`。在编译期间，编译器实际上会为适合该调用的 `Sum()` 创建相应代码，并且会递归进行，直到处理完所有参数。

## 注意

> 你可能已经注意到清单 14.7 中省略号 (...) 的用法。与模板一起使用的省略号告诉编译器，该模板类或函数可以接受任意数量的任意类型模板参数。

变量模板是 C++ 的一项强大补充，可应用于数学处理，也可用于完成某些简单任务。使用变量模板的程序员可以省去以各种重载版本实现函数的重复工作；因此，他们可以创建更短、更易于维护的代码。

## 注意

> 你可以使用运算符 `sizeof...()` 来确定传递给变量模板调用的模板参数数量。在清单 14.7 中，你可以像下面这样在类似 `sum()` 的函数内部使用此运算符：

```
int arrNums[sizeof...(Rest)];
// length of array evaluated using sizeof...() at compile time
```

> 不要将 `sizeof...()` 与 `sizeof(Type)` 混淆。后者返回类型的大小，而前者返回发送给可变参数模板的模板参数数量。

变量模板的支持还带来了对元组的标准支持。`std::tuple` 是一个实现元组的类模板。它可以使用可变数量的成员元素和类型进行实例化。这些元素可以使用标准库函数 `std::get` 单独访问。清单 14.8 演示了 `std::tuple` 的实例化和用法。

## 输入

## 清单 14.8 实例化和使用 `std::tuple`

```
0: #include <iostream>
1: #include <tuple>
2: #include <string>
3: using namespace std;
4:
5: template <typename tupleType>
6: void DisplayTupleInfo(tupleType& tup)
```

