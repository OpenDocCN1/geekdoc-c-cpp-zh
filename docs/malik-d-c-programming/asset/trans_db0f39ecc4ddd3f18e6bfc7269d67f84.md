
e. gpa 是一个大小为 50 的数组。表达式 [50] 应该在 gpa 之后。正确的语句是：double gpa[50];

f. LENGTH 必须声明为整型，例如 int。正确的语句是：const int LENGTH = 26;

g. 此声明正确。

5. 0 到 98

7. 0 1 4 9 16 32 1 4 32 36

9. 1 2 2 4 8 32 224 6944

```
11. int myList[10];

for (int i = 0; i < 10; i++)
    myList[i] = (i);
```

13. 如果数组索引小于 0 或大于 arraySize - 1，则我们说该数组索引越界。C++ 不会检查数组索引是否在范围内。

```
15. a. double heights[10] = { 5.2, 6.3, 5.8, 4.9, 5.9, 5.2, 5.7, 6.7, 7.1, 5.10, 6.0 };
or
double heights[] = { 5.2, 6.3, 5.8, 4.9, 5.9, 5.2, 5.7, 6.7, 7.1, 5.10, 6.0 };
b. int weights[7] = { 120, 125, 137, 140, 150, 180, 210 };
or
int weights[] = { 120, 125, 137, 140, 150, 180, 210 };
c. char specialSymbols[9] = { '$', '*', '#', '%', '@', '^', 'g', '!', '^' };
d. string seasons[4] = { "fall", "winter", "spring", "summer" };
or
string seasons[] = { "fall", "winter", "spring", "summer" };
```

```
17. list[0] = 6, list[1] = 10, list[2] = 14, list[3] = 18, list[4] = 22, list[5] = 0, list[6] = 0.
```

19. 16 32 44 56 68 37 20

21. a. 正确。
b. 正确。
c. 不正确。score 的大小是 50，因此调用应为 tryMe(score, 50);
d. 正确。
e. 不正确。数组 gpa 的类型是 double，而 tryMe 的参数 x 的类型是 int。因此会出现数据类型不匹配错误。

| 1 | 25000.00 | 750.00 |
| 2 | 36500.00 | 1095.00 |
| 3 | 85000.00 | 2550.00 |
| 4 | 62500.00 | 1875.00 |
| 5 | 97000.00 | 2910.00 |

- 25. 列表元素：11 16 21 26 30

- 27.
| 1 | 3 | 50 | 10.70 | 235.31 |
| 2 | 7.20 | 6.50 | 294.05 | |
| 3 | 10.50 | 12.00 | 791.68 | |
| 4 | 9.80 | 10.50 | 646.54 | |
| 5 | 6.50 | 8.00 | 326.73 | |

- 29. 没有。

- 31. 2 3 3 2 4 7 16 20

33. 没有，因为在编译时，形式参数列表没有第一个或最后一个元素。

- 35. a. 无效；赋值运算符未为 C 字符串定义。
b. 无效；关系运算符未为 C 字符串定义。
c. 无效；赋值运算符未为 C 字符串定义。
d. 有效

- 37. a. strcpy(str1, "Sunny Day");
b. length = strlen(str1);
c. strcpy(str2, name);
d. if (strcmp(str1, str2) <= 0)
    cout << str1 << endl;
  else
    cout << str2 << endl;

```
int temp[3][4] = {{6, 8, 12, 9},
    {17, 5, 10, 6},
    {14, 13, 16, 20}};
```

- 41. a. 30; b. 5; c. 6; d. 行; e. 列

- 43. a. beta 已初始化为 0。
b. beta 的第一行：0 1 2
   beta 的第二行：1 2 3
   beta 的第三行：2 3 4
c. beta 的第一行：0 0 0
   beta 的第二行：0 1 2
   beta 的第三行：0 2 4
d. beta 的第一行：0 2 0
   beta 的第二行：2 0 2
   beta 的第三行：0 2 0
e. beta 的第一行：0 0 0
   beta 的第二行：0 1 2
   beta 的第三行：0 2 1

## Chapter 9

- 1. a. 假; b. 真; c. 假; d. 假; e. 假; f. 假; g. 假; h. 真; i. 假; j. 真; k. 真

```
3. carType newCar;
newCar.manufacturer = "GMT";
newCar.model = "Cyclone";
newCar.modelType = "sedan";
newCar.color = "blue";
newCar.numOfDoors = 4;
newCar.cityMileage = 28;
newCar.highwayMileagePerGallon = 32;
newCar.yearModel = 2006;
newCar.price = 25000.00;
```

```
5. fruitType fruit;
fruit.name = "banana";
fruit.color = "yellow";
fruit.fat = 1;
fruit.sugar = 15;
fruit.carbohydrate = 22;
```

```
7. if (firstHouse.style == secondHouse.style &&
   firstHouse.price == secondHouse.price)
   cout << "true" << endl;
else
   cout << "false" << endl;
```

- 9. 赋值语句和函数返回值。

```
11. student.name.first = "Linda";
student.name.last = "Brown";
student.gpa = 3.78;
student.course.name = "Calculus";
student.course.callNum = 23827;
student.course.credits = 4;
student.course.grade = 'A';
```

- 13.
- a. 无效，newEmployee 的成员 name 是一个结构体。请指定成员名以存储值 "John Smith"。例如：
  newEmployee.name.first = "John";
  newEmployee.name.last = "Smith";
- b. 无效；newEmployee 的成员 name 是一个结构体。结构体没有聚合输出操作。正确的语句是：
  cout << newEmployee.name.first << " "
  << newEmployee.name.last << endl;
- c. 有效
- d. 有效
- e. 无效；employees 是一个数组。数组没有聚合赋值操作。

```
15. partsType inventory [100];
17. void getData(partsType& pType)
{
    for (int j = 0; j < length; j++)
    {
        cin >> pType.partName;
        cin >> pType.partNum;
        cin >> pType.price;
        cin >> pType.quantitiesInStock;
    }
}

for (int j = 0; j < 100; j++)
    getData(inventory [i]);
```

## Chapter 10

- 1. a. 假; b. 假; c. 真; d. 假; e. 假

- 3. 函数 print 的类型缺失。另外，构造函数没有类型。第 5 行和第 6 行的语句应为：
  void print() const
  temp(int = 0, int = 0); //Line 5
  //Line 6

- 5. 类不是函数。private 后的分号应为冒号，} 后缺少分号。另外，构造函数没有类型。第 1、8、9 和 13 行的语句应为：
  class discover //Line 1
  discover(string, int, int); //Line 8
  private: //Line 9
  }; //Line 13

- 7. a. void bagType::set(string s, double a, double b, double c, double d)
  {
      style = s;
      l = a;
      w = b;
      h = c;
      price = d;
  }
  
  b. void bagType::print() const
  {
      cout << "Bag Type: " << style << ", length = " << l
<< ", width = " << w << ", height = " << h
<< ", price = $" << price << endl;
  }
```

```
c. bagType::bagType()
{
    style = "";
    l = 0.0;
    w = 0.0;
    h = 0.0;
    price = 0.0;
}
```

```
d. newBag.print();
```

```
e. bagType tempBag("backPack", 15, 8, 20, 49.99);
```

9. 函数 print、getSalary 和 getNumOfServiceYears 是访问器；函数 setData 和 updateSalary 是修改器。

11. a: 27; b: 8; c: 1; d: 9

- 13. a. 14
b. 3

c. 类 temporary 只有一个构造函数。因为这是一个带有默认参数的构造函数，它可以在不指定任何参数的情况下用于初始化对象。例如，以下语句创建对象 newObject，其实例变量分别初始化为 ""、0 和 0：temporary newObject

15. 第 1 行的语句创建 object1 并将该对象的实例变量初始化为 ""、0.0，即 object1.description = "";、object1.first = 0.0; 和 object1.second = 0.0;。第 2 行的语句创建 object2 并按以下方式初始化该对象的实例变量：object2.description = "rectangle";、object2.first = 3.0; 和 object2.second = 5.0;。第 3 行的语句创建 object3 并按以下方式初始化该对象的实例变量：object3.description = "circle";、object3.first = 6.5; 和 object3.second = 0.0;。第 4 行的语句创建 object4 并按以下方式初始化该对象的实例变量：object4.description = "cylinder";、object4.first = 6.0; 和 object4.second = 3.5;。

17. 类对象有两个内置操作：成员访问 (.,) 和赋值 (=)。

```
19. a. int testClass::sum()
{
    return x + y;
}
void testClass::print() const
{
cout << "x = " << x << ", y = " << y << endl;
}
```

```
testClass::testClass()
{
    x = 0;
    y = 0;
}
```

```
testClass::testClass(int a, int b)
{
    x = a;
    y = b;
}
```

b. 一个可能的解决方案。（我们假设包含类 testClass 定义的头文件名为 Exercise19Ch10.h。）

```
#include <iostream>
#include "Exercise19Ch10.h"

int main()
{
    testClass one;
    testClass two(4, 5);

    one.print();
    two.print();

    return 0;
}
```

- 21.
- a. personType student ("Buddy", "Arora");
- b. student.print();
- c. student.setName("Susan", "Gilbert");

23. 构造函数是类的成员，在实例化类对象且对象声明中指定了对构造函数的调用时，它会自动执行。构造函数包含在类中，以便在声明对象时对其进行正确初始化。

25. 析构函数是类的成员，如果包含在类中，当类对象超出作用域时，它会自动执行。其主要目的是释放对象创建的动态内存。

- 27.
- a. myClass::count = 0;
- b. myClass::incrementCount();
- c. myClass::printCount();
- d. int myClass::count = 0;
  void myClass::setX(int a)
  {

