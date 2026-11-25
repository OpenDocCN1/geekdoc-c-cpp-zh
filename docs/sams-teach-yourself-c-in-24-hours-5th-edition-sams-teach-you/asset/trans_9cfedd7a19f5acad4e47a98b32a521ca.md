
## LISTING 13.2 ConstPasser.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     SimpleCat(SimpleCat&);
8:     ~SimpleCat();
9:
10:    int GetAge() const { return itsAge; }
11:    void SetAge(int age) { itsAge = age; }
12:
13:   private:
14:     int itsAge;
15: };
16:
17: SimpleCat::SimpleCat()
18: {
19:   std::cout << "Simple Cat Constructor ...\n";
20:   itsAge = 1;
21: }
22:
23: SimpleCat::SimpleCat(SimpleCat&)
24: {
25:   std::cout << "Simple Cat Copy Constructor ...\n";
26: }
27:
28: SimpleCat::~SimpleCat()
29: {
30:   std::cout << "Simple Cat Destructor ...\n";
31: }
32:
33: const SimpleCat * const
34: FunctionTwo (const SimpleCat *const theCat);
35:
36: int main()
37: {
38:   std::cout << "Making a cat ...\n";
39:   SimpleCat Frisky;
40:   std::cout << "Frisky is ";
41:   std::cout << Frisky.GetAge() << " years old\n";
42:   int age = 5;
43:   Frisky.SetAge(age);
44:   std::cout << "Frisky is ";
45:   std::cout << Frisky.GetAge() << " years old\n";
46:   std::cout << "Calling FunctionTwo ...\n";
47:   FunctionTwo(&Frisky);
48:   std::cout << "Frisky is ";
49:   std::cout << Frisky.GetAge() << " years old\n";
50:   return 0;
51: }
52: // functionTwo, passes a const pointer
53: const SimpleCat * const
54: FunctionTwo (const SimpleCat * const theCat)
56: {
57:     std::cout << "Function Two. Returning . . .\n";
58:     std::cout << "Frisky is now " << theCat->GetAge();
59:     std::cout << " years old\n";
60:     // theCat->SetAge(8); const!
61:     return theCat;
62: }
```

输出如下：

```
Making a cat...
Simple Cat Constructor...
Frisky is 1 years old
Frisky is 5 years old
Calling FunctionTwo...
Function Two. Returning...
Frisky is now 5 years old
Frisky is 5 years old
Simple Cat Destructor...
```

SimpleCat 添加了两个访问器函数：第 10 行的 GetAge() 是一个 const 函数；第 11 行的 SetAge() 不是。它还在第 14 行添加了成员变量 itsAge。

构造函数、拷贝构造函数和析构函数仍然定义用于显示它们的消息。但是，拷贝构造函数从未被调用，因为对象是按引用传递且未创建副本。在第 39 行，创建了一个对象，其默认年龄在第 40 和 41 行打印。

在第 43 行，通过访问器 SetAge() 设置 itsAge，结果在第 43 和 44 行显示。本程序未使用 FunctionOne()，但调用了 FunctionTwo()。

FunctionTwo() 略有更改；参数和返回值现在在第 33 和 34 行声明，以接受指向常量对象的常量指针并返回指向常量对象的常量指针。

由于参数和返回值仍然按引用传递，未创建副本，且未调用拷贝构造函数。但是，FunctionTwo() 中的指针现在是常量的，因此不能调用非 const 成员函数 SetAge()。如果第 60 行对 SetAge() 的调用未被注释掉，程序将无法编译。

请注意，main() 中创建的对象不是常量的，Frisky 可以调用 SetAge()。该非常量对象的地址被传递给 FunctionTwo()，但由于 FunctionTwo() 的声明将指针声明为常量指针，该对象被视为常量。

## 引用作为指针的替代方案

ConstPasser 程序解决了创建额外副本的问题，节省了对拷贝构造函数和析构函数的调用。它使用指向常量对象的常量指针，从而解决了被调用函数对作为参数传递的对象进行非法修改的问题。但是，该方法仍然有些笨拙，因为传递给函数的对象是指针。

由于你知道参数永远不会为 NULL，如果传递引用而不是指针，则使用函数会更容易。清单 13.3 中的 RefPasser 程序将之前的项目重写为使用引用而不是指针。

## LISTING 13.3 RefPasser.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: class SimpleCat
4: {
5: public:
6: SimpleCat();
7: SimpleCat(SimpleCat&);
8: ~SimpleCat();
9:
10: int GetAge() const { return itsAge; }
11: void SetAge(int age) { itsAge = age; }
12:
13: private:
14: int itsAge;
15: };
16:
17: SimpleCat::SimpleCat()
18: {
19: std::cout << "Simple Cat Constructor...\n";
20: itsAge = 1;
21: }
22:
23: SimpleCat::SimpleCat(SimpleCat&)
24: {
25: std::cout << "Simple Cat Copy Constructor...\n";
26: }
27:
28: SimpleCat::~SimpleCat()
29: {
30: std::cout << "Simple Cat Destructor...\n";
31: }
32:
33: const SimpleCat & FunctionTwo (const SimpleCat & theCat);
34:
35: int main()
36: {
37: std::cout << "Making a cat...\n";
38: SimpleCat Frisky;
39:     std::cout << "Frisky is " << Frisky.GetAge()
40:          << " years old\n";
41:
42:     int age = 5;
43:     Frisky.SetAge(age);
44:     std::cout << "Frisky is " << Frisky.GetAge()
45:          << " years old\n";
46:
47:     std::cout << "Calling FunctionTwo...\n";
48:     FunctionTwo(Frisky);
49:     std::cout << "Frisky is " << Frisky.GetAge()
50:          << " years old\n";
51:
52:     return 0;
53: }
54: // functionTwo passes a ref to a const object
55: const SimpleCat & FunctionTwo (const SimpleCat & theCat)
56: {
57:     std::cout << "Function Two. Returning...\n";
58:     std::cout << "Frisky is now " << theCat.GetAge()
59:          << " years old\n";
60:     // theCat.SetAge(8); const!
61:     return theCat;
62: }
```

该程序的输出如下：

```
Making a cat...
Simple Cat Constructor...
Frisky is 1 years old
Frisky is 5 years old
Calling FunctionTwo...
Function Two. Returning...
Frisky is now 5 years old
Frisky is 5 years old
Simple Cat Destructor...
```

输出与之前程序生成的输出相同。唯一的显著变化是 FunctionTwo() 现在获取并返回指向常量对象的引用。再次说明，使用引用比使用指针稍微简单一些，并且使用 const 提供的相同节省、效率和安全性得以实现。

## 何时使用引用和何时使用指针

通常，C++ 程序员强烈偏爱引用而非指针，因为引用更简洁、更易于使用。但是，引用不能重新赋值。如果你需要先指向一个对象，然后再指向另一个对象，则必须使用指针。引用不能为 NULL，因此如果相关对象有可能为 NULL，则必须使用指针而不是引用。如果你想从堆中分配动态内存，则必须使用指针，如前几章讨论的那样。

## 不要返回超出作用域的对象的引用！

C++ 程序员学会按引用传递后，往往会过度使用。但是，有可能过犹不及。请记住，引用始终是指向其他对象的别名。如果你将引用传入或传出函数，请务必问自己：“我正在为哪个对象创建别名，并且该对象在每次使用时是否仍然存在？”

清单 13.4 中的 ReturnRef 程序说明了返回指向不再存在的对象的引用的危险。

## LISTING 13.4 ReturnRef.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat(int age, int weight);
7:     ~SimpleCat() {}
8:     int GetAge() { return itsAge; }
9:     int GetWeight() { return itsWeight; }
10:   private:
11:     int itsAge;
12:     int itsWeight;
13: };
14:
15: SimpleCat::SimpleCat(int age, int weight):
16:   itsAge(age), itsWeight(weight) {}
17:
18: SimpleCat &TheFunction();
19:
20: int main()
21: {
22:   SimpleCat &Cat = TheFunction();
23:   int age = Cat.GetAge();
24:   std::cout << "Cat is " << age << " years old!\n";
25:   return 0;
26: }
27:
28: SimpleCat &TheFunction()
29: {
30:   SimpleCat Frisky(5,9);
31:   return Frisky;
32: }
```
