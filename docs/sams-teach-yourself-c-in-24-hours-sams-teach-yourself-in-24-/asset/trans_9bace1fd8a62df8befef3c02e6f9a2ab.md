
### 清单 16.2 续

```
26:
27: class Dog : public Mammal
28: {
29: // constructors
30: Dog(): breed(YORKIE) {}
31: Dog(int) {}
32:
33: // accessors
34: BREED getBreed() const { return breed; }
35: void setBreed(BREED newBreed) { breed = newBreed; }
36:
37: // other methods
38: void wagTail() { std::cout << "Tail wagging ...\n"; }
39: void begForFood() { std::cout << "Begging for food ...\n"; }
40:
41: private:
42: BREED breed;
43: };
44:
45: int main()
46: {
47: Dog fido;
48: fido.speak();
49: fido.wagTail();
50: std::cout << "Fido is " << fido.getAge() << " years old\n";
51: return 0;
52: }
```

运行 Mammal2 时，会出现以下输出：

Mammal sound!
Tail wagging ...
Fido is 2 years old

在第 5-25 行，Mammal 类被声明，包含多个内联成员函数。在第 27-44 行，Dog 类被声明为 Mammal 的派生类。这些声明使所有狗对象都拥有年龄、体重和品种。

在第 48 行，声明了一个名为 fido 的 Dog，它继承了 Mammal 的所有属性和 Dog 的所有属性。因此，fido 可以调用 wagTail()、speak() 和 sleep()。

## 构造函数和析构函数

关于 C++ 中继承需要理解的一个重要方面是：创建派生类对象时，会调用多个构造函数。

Dog 对象是 Mammal 对象。在 Mammal2 程序中创建 fido 时，首先调用其基类构造函数，创建一个 Mammal，然后调用 Dog 构造函数，完成 Dog 对象的构造。因为 fido 是在不带参数的情况下创建的，所以在每种情况下都调用了默认构造函数。

销毁 fido 对象时，首先调用 Dog 析构函数，然后调用 Fido 中 Mammal 部分的析构函数。每个析构函数都有机会清理对象中各自部分的内容。构造函数按继承顺序调用。析构函数按继承的逆序调用。

### 清单 16.3 Mammal3.cpp 的完整文本

```
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7: public:
8:     // constructors
9:     Mammal();
10:    ~Mammal();
11:
12:     // accessors
13:     int getAge() const { return age; }
14:     void setAge(int newAge) { age = newAge; }
15:     int getWeight() const { return weight; }
16:     void setWeight(int newWeight) { weight = newWeight; }
17:
18:     // other methods
19:     void speak() const { std::cout << "Mammal sound!\n"; }
20:     void sleep() const { std::cout << "shhh. I'm sleeping.\n"; }
21:
22: protected:
23:     int age;
24:     int weight;
25: };
26:
27: class Dog : public Mammal
28: {
29: public:
30:     // constructors
31:     Dog();
32:    ~Dog();
33:
34:     // accessors
35:     BREED getBreed() const { return breed; }
36:     void setBreed(BREED newBreed) { breed = newBreed; }
37:
38:     // other methods
39:     void wagTail() { std::cout << "Tail wagging ...\n"; }
40:     void begForFood() { std::cout << "Begging for food ...\n"; }
41: private:
42: BREED breed;
43: };
44:
45: Mammal::Mammal():
46: age(1),
47: weight(5)
48: {
49: std::cout << "Mammal constructor ...\n";
50: }
51:
52: Mammal::~Mammal()
53: {
54: std::cout << "Mammal destructor ...\n";
55: }
56:
57: Dog::Dog():
58: breed(YORKIE)
59: {
60: std::cout << "Dog constructor ...\n";
61: }
62:
63: Dog::~Dog()
64: {
65: std::cout << "Dog destructor ...\n";
66: }
67:
68: int main()
69: {
70: Dog fido; // create a dog
71: fido.speak();
72: fido.wagTail();
73: std::cout << "Fido is " << fido.getAge() <<
74: " years old\n";
75: return 0;
76: }
```

程序的输出如下：

Mammal constructor ...
Dog constructor ...
Mammal sound!
Tail wagging ...
Fido is 1 years old
Dog destructor ...
Mammal destructor ...

Mammal3 程序在调用构造函数和析构函数时显示文本。
创建 fido 时，首先调用 Mammal 的构造函数，然后调用 Dog 的构造函数。
此时 Dog 完全存在，其成员函数可以被调用。当 main() 函数在第 76 行结束且 fido
超出作用域时，会调用 Dog 的析构函数，随后调用 Mammal 的析构函数。

## 向基类构造函数传递参数

你可能希望重载 Mammal 的构造函数以设置特定年龄，并重载 Dog 的构造函数以设置品种。如何将年龄和体重参数传递给 Mammal 中的正确构造函数？如果 Dog 需要初始化体重而 Mammal 不需要，该怎么办？

可以在类初始化期间编写基类名称及其期望的参数来执行基类初始化，如 Mammal4 程序（清单 16.4）所示。

### 清单 16.4 Mammal4.cpp 的完整文本

```
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7:   public:
8:     // constructors
9:     Mammal();
10:   Mammal(int age);
11:   ~Mammal();
12:
13:   // accessors
14:   int getAge() const { return age; }
15:   void setAge(int newAge) { age = newAge; }
16:  int getWeight() const { return weight; }
17:   void setWeight(int newWeight) { weight = newWeight; }
18:
19:   // other methods
20:   void speak() const { std::cout << "Mammal sound!\n"; }
21:   void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }
22:
23:  protected:
24:   int age;
25:   int weight;
26: };
27:
28: class Dog : public Mammal
29: {
30:   public:
31:     // constructors
32:     Dog();
33:   Dog(int age);
34:  Dog(int age, int weight);
35:  Dog(int age, BREED breed);
36:  Dog(int age, int weight, BREED breed);
37:   ~Dog();
38:
39:   // accessors
40:   BREED getBreed() const { return breed; }
41: void setBreed(BREED newBreed) { breed = newBreed; }
42:
43// other methods
44: void wagTail() { std::cout << "Tail wagging ...\n"; }
45: void begForFood() { std::cout << "Begging for food ...\n"; }
46:
47: private:
48: BREED breed;
49: };
50:
51: Mammal::Mammal():
52: age(1)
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
99: Dog::Dog(int age, BREED newBreed):
100: Mammal(age),
101: breed(newBreed)
102: {
103: 
104: std::cout << "Dog(int, BREED) constructor ...\n";
105: }
106: 
107: Dog::~Dog()
108: {
109: std::cout << "Dog destructor ...\n";
110: }
111: 
112: int main()
113: {
114: Dog fido;
115: Dog rover(5);
116: Dog buster(3, YORKIE);
117: Dog yorkie(3, YORKIE);
118: Dog dobbie(4, 20, DOBERMAN);
119: fido.speak();
120: rover.wagTail();
121: std::cout << "rover is "
122:<< rover.getAge() << " years old\n";
123: std::cout << "Dobbie weighs "
124:<< dobbie.getWeight() << " pounds\n";
125: return 0;
126: }
```

### 清单 16.4 续

Mammal4 程序显示以下输出，其中添加了行号以便在本节中引用（但这些行号不会出现在实际输出中）：

- 1: Mammal constructor ...
- 2: Dog constructor ...
- 3: Mammal(int) constructor ...
- 4: Dog(int) constructor ...
- 5: Mammal(int) constructor ...
- 6: Dog(int, int) constructor ...
- 7: Mammal(int) constructor ...
- 8: Dog(int, BREED) constructor ...
- 9: Mammal(int) constructor ...
- 10: Dog(int, int, BREED) constructor ...
- 11: Mammal sound!
- 12: Tail wagging!
- 13: Yorkie is 3 years old
- 14: Dobbie weighs 20 pounds
- 15: Dog destructor ...
- 16: Mammal destructor ...
- 17: Dog destructor ...
- 18: Mammal destructor ...
- 19: Dog destructor ...
- 20: Mammal destructor ...
- 21: Dog destructor ...
- 22: Mammal destructor ...
- 23: Dog destructor ...
- 24: Mammal destructor ...

