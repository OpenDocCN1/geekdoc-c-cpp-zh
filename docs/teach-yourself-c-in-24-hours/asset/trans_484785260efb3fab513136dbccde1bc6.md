

将 age 和 weight 设为 public，但这并不可取。你不希望其他类直接访问这些数据成员。

你想要的是让数据对该类及其派生类可见，这通过 protected 实现。protected 数据成员和函数对派生类完全可见，但在其他情况下则是私有的。

有三种访问说明符：public、protected 和 private。如果一个函数持有某个类的实例，它可以访问该类的所有公共成员数据和函数。然而，类的成员函数可以访问其派生自的任何类的所有私有数据成员和函数。

因此，函数 Dog::wagTail() 可以访问私有数据 breed，并可以访问 Mammal 类中的 protected 数据。

即使在 Mammal 和 Dog 之间有其他类（例如 DomesticAnimals），Dog 类仍然可以访问 Mammal 的 protected 成员，前提是这些其他类具有 public 继承。

清单 16.2 中的 Mammal2 程序演示了如何创建 Dog 类型的对象并访问其数据和成员函数。

## 清单 16.2 Mammal2.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7: public:
8: // constructors
9: Mammal(): age(2), weight(5) {
10: }
11: ~Mammal(){}
12:
13: // accessors
14: int getAge() const { return age; }
15: void setAge(int newAge) { age = newAge; }
16: int getWeight() const { return weight; }
17: void setWeight(int newWeight) { weight = newWeight; }
18:
19: // other methods
20: void speak() const { std::cout << "Mammal sound!\n"; }
21: void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }
22:
23: protected:
24: int age;
25: int weight;
26: };

27: class Dog : public Mammal
28: {
29: public:
30: // constructors
31: Dog(): breed(YORKIE) {}
32: ~Dog() {}
33:
34: // accessors
35: BREED getBreed() const { return breed; }
36: void setBreed(BREED newBreed) { breed = newBreed; }
37:
38: // other methods
39: void wagTail() { std::cout << "Tail wagging ...\n"; }
40: void begForFood() { std::cout << "Begging for food ...\n"; }
41:
42: private:
43: BREED breed;
44: };
45:
46: int main()
47: {
48: Dog fido;
49: fido.speak();
50: fido.wagTail();
51: std::cout << "Fido is " << fido.getAge() << " years old\n";
52: return 0;
53: }
```

运行 Mammal2 时，会出现以下输出：

Mammal sound!
Tail wagging ...
Fido is 2 years old

在第 5–25 行，Mammal 类带有多个内联成员函数进行声明。在第 27–44 行，Dog 类被声明为 Mammal 的派生类。这些声明使所有 Dog 对象都拥有 age、weight 和 breed。

在第 48 行，声明了一个名为 fido 的 Dog，它继承了 Mammal 的所有属性和 Dog 的所有属性。因此，fido 知道如何 wagTail()、speak() 和 sleep()。

## 构造函数和析构函数

关于 C++ 继承需要理解的一个重要方面是，创建派生类对象时会调用多个构造函数。

Dog 对象是 Mammal 对象。在 Mammal2 程序中创建 fido 时，首先调用其基类构造函数，创建一个 Mammal，然后调用 Dog 构造函数，完成 Dog 对象的构造。因为 fido 是无参数创建的，所以每种情况下都调用了默认构造函数。

销毁 fido 对象时，首先调用 Dog 析构函数，然后调用 Fido 中 Mammal 部分的析构函数。每个析构函数都有机会清理其自身部分的对象。构造函数按继承顺序调用。析构函数按继承的逆序调用。

清单 16.3 中的 Mammal3 程序演示了如何为属于派生类的对象调用构造函数和析构函数。

## 清单 16.3 Mammal3.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7: public:
8: // constructors
9: Mammal();
10: ~Mammal();
11:
12: // accessors
13: int getAge() const { return age; }
14: void setAge(int newAge) { age = newAge; }
15: int getWeight() const { return weight; }
16: void setWeight(int newWeight) { weight = newWeight; }
17:
18: // other methods
19: void speak() const { std::cout << "Mammal sound!\n"; }
20: void sleep() const { std::cout << "shhh. I'm sleeping.\n"; }
21:
22: protected:
23: int age;
24: int weight;
25: };
26:
27: class Dog : public Mammal
28: {
29: public:
30: // constructors
31: Dog();
32: ~Dog();
33:
34: // accessors
35: BREED getBreed() const { return breed; }
36: void setBreed(BREED newBreed) { breed = newBreed; }
37:
38: // other methods
39: void wagTail() { std::cout << "Tail wagging ...\n"; }
40: void begForFood() { std::cout << "Begging for food ...\n"; }
41:
42: private:
43: BREED breed;
44: };
45:
46: Mammal::Mammal():
47: age(1),
48: weight(5)
49: {
50: std::cout << "Mammal constructor ...\n";
51: }
52:
53: Mammal::~Mammal()
54: {
55: std::cout << "Mammal destructor ...\n";
56: }
57:
58: Dog::Dog():
59: breed(YORKIE)
60: {
61: std::cout << "Dog constructor ...\n";
62: }
63:
64: Dog::~Dog()
65: {
66: std::cout << "Dog destructor ...\n";
67: }
68:
69: int main()
70: {
71: Dog fido; // create a dog
72: fido.speak();
73: fido.wagTail();
74: std::cout << "Fido is " << fido.getAge() << " years old\n";
75: return 0;
76: }
```

程序的输出如下：

```
Mammal constructor ...
Dog constructor ...
Mammal sound!
Tail wagging ...
Fido is 1 years old
Dog destructor ...
Mammal destructor ...
```

Mammal3 程序在调用构造函数和析构函数时显示文本。创建 fido 时，先调用 Mammal 的构造函数，然后调用 Dog 的构造函数。此时 Dog 完全存在，其成员函数可以被调用。当 fido 随 main() 函数在第 76 行结束而超出作用域时，先调用 Dog 的析构函数，然后调用 Mammal 的析构函数。

## 将参数传递给基类构造函数

你可能希望重载 Mammal 的构造函数以设置特定年龄，并重载 Dog 的构造函数以设置品种。如何将 age 和 weight 参数传递给 Mammal 中的正确构造函数？如果 Dog 需要初始化 weight 而 Mammal 不需要，该怎么办？

基类初始化可以在类初始化期间执行，方法是编写基类名称后跟基类期望的参数，如 Mammal4 程序（清单 16.4）所示。

## 清单 16.4 Mammal4.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7: public:
8: // constructors
9: Mammal();
10: Mammal(int age);
11: ~Mammal();
12:
13: // accessors
14: int getAge() const { return age; }
15: void setAge(int newAge) { age = newAge; }
16: int getWeight() const { return weight; }
17: void setWeight(int newWeight) { weight = newWeight; }
18:
19: // other methods
20: void speak() const { std::cout << "Mammal sound!\n"; }
21: void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }
22:
23: protected:
24: int age;
25: int weight;
26: };
27:
28: class Dog : public Mammal
29: {
30: public:
31: // constructors
32: Dog();
33: Dog(int age);
34: Dog(int age, int weight);
35: Dog(int age, BREED breed);
36: Dog(int age, int weight, BREED breed);
37: ~Dog();
38:
39: // accessors
40: BREED getBreed() const { return breed; }
41: void setBreed(BREED newBreed) { breed = newBreed; }
42:
43: // other methods
44: void wagTail() { std::cout << "Tail wagging ...\n"; }
45: void begForFood() { std::cout << "Begging for food ...\n"; }
46:
47: private:
48: BREED breed;
49: };
50:
51: Mammal::Mammal():
52: age(1),
53: weight(5)
54: {
55: std::cout << "Mammal constructor ...\n";
56: }
57:
58: Mammal::Mammal(int age):
59: age(age),
60: weight(5)
61: {
62: std::cout << "Mammal(int) constructor ...\n";
63: }
64:
65: Mammal::~Mammal()
66: {
67: std::cout << "Mammal destructor ...\n";
68: }
69:
70: Dog::Dog():
71: Mammal(),
72: breed(YORKIE)
73: {
74: std::cout << "Dog constructor ...\n";
75: }
76:
77: Dog::Dog(int age):
78: Mammal(age),
79: breed(YORKIE)
80: {
81: std::cout << "Dog(int) constructor ...\n";
82: }
83:
84: Dog::Dog(int age, int newWeight):
85: Mammal(age),
86: breed(YORKIE)
87: {
88: weight = newWeight;
89: std::cout << "Dog(int, int) constructor ...\n";
90: }
91:
92: Dog::Dog(int age, int newWeight, BREED breed):
93: Mammal(age),
94: breed(breed)
95: {
96: weight = newWeight;
97: std::cout << "Dog(int, int, BREED) constructor ...\n";
98: }
```

