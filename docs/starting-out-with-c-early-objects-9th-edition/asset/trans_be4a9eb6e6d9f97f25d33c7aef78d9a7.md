

```cpp
struct Measurement
{
    int miles;
    double hours;
};
```

```cpp
struct Destination
{
    string city;
    Measurement travelTime;
};
```

```cpp
Destination places [20];
places[4].city = "Tupelo";
places[4].travelTime.miles = 375;
places[4].travelTime.hours = 7.5;
```

## 第 9 章

线性搜索算法仅使用循环遍历数组的每个元素，将每个元素的值与要查找的值进行比较。二分查找算法要求数组中的值已按顺序排序，它从数组中间的元素开始搜索。如果中间元素的值大于要查找的值，算法接下来测试数组前半部分中间的元素。如果中间元素的值小于要查找的值，算法接下来测试数组后半部分中间的元素。每次数组测试一个元素且未找到要查找的值时，它就会排除数组剩余部分的一半。此方法持续进行，直到找到该值或不再有可测试的元素。二分查找比线性搜索更高效。

- 500
- 10
- 经常查找的项目可以存储在数组开头附近。
- 正确
- 将 if 语句中的 > 符号改为 < 符号。该行现在将读作 if (array[count] < array[count + 1])
- 最后一个值现在已排序。
- 第一个值（位置 0）现在已排序。
- 选择排序
- 基本操作是指无论正在求解的问题规模如何，都需要恒定时间的操作。
- 算法的最坏情况复杂度函数 f(n) 是衡量算法求解规模为 n 且耗时最多的问题实例所需时间的指标。
- 因为 10n 和 25n 仅相差一个常数因子，而常数因子不重要，所以这两个算法被认为效率等价。

说 \( f(n) \) 属于 \( O(g(n)) \) 意味着存在一个正常数 \( K \)，使得对所有 \( n \ge 1 \) 都有 \( f(n) \le Kg(n) \)。这意味着对于大规模问题，复杂度函数为 \( f(n) \) 的算法不比复杂度函数为 \( g(n) \) 的算法差。

要证明 \( 100n^3 + 50n^2 + 75 \) 属于 \( O(20n^3) \)，我们必须证明存在某个常数 \( K \)，使得对所有 \( n \ge 1 \) 都有 \( 100n^3 + 50n^2 + 75 \le K(20n^3) \)。
观察到对于所有 \( n \ge 1 \)
\[
\frac{100n^3 + 50n^2 + 75}{20n^3} = 5 + \frac{5}{2n} + \frac{75}{20n^3} \le 5 + 5 + 75 \le 85
\]
因此，我们找到了满足不等式的常数 \( K \)，即 \( K = 85 \)。

假设对于所有 \( n \ge 1 \) 都有 \( g(n) \ge 1 \)，则对于所有 \( n \ge 1 \) 都有 \( 100 \le 100 g(n) \)。这意味着对于所有 \( n \ge 1 \) 都有 \( g(n) + 100 \le g(n) + 100g(n) = 101g(n) \)。现在，如果 \( f(n) \) 属于 \( O(g(n)+100) \)，则存在一个正数 \( K \)，使得对所有 \( n \ge 1 \) 都有 \( f(n) \le K(g(n)+100) \le 101Kg(n) \)。取 \( K_1 = 101K \)，我们可以看到对于所有 \( n \ge 1 \) 都有 \( f(n) \le K_1g(n) \)。

## 第 10 章

```cpp
cout << &count;
```

```cpp
double *dPtr;
```

乘法运算符，指针声明，间接运算符

```
50 60 70
500 300 140
```

```cpp
for (int x = 0; x < 100; x++)
cout << *(array + x) << endl;
```

12040

- A) 有效
- B) 有效
- C) 无效。只有加法和减法是指针的有效算术运算。
- D) 无效。只有加法和减法是指针的有效算术运算。
- E) 有效

- A) 有效
- B) 有效
- C) 无效。fvar 是 float 类型，而 iptr 是指向 int 的指针。
- D) 有效
- E) 无效。ivar 必须在使用前定义。

- A) 正确
- B) 错误
- C) 正确
- D) 错误

- 10.10 makeNegative (&num);
- 10.11 void convert(double *val)
  {
      *val *= 2.54;
  }
- 10.12 A
- 10.13 ip = new int;
  delete ip;
- 10.14 ip = new int[500];
  delete [] ip;
- 10.15 值为地址 0 的指针
- 10.16 char *getname(char *name)
  {
      cout << "Enter your name: ";
      cin.getline(name, 81);
      return name;
  }
- 10.17 char *getname()
  {
      char name[81];
      cout << "Enter your name: ";
      cin.getline(name, 81);
      return name;
  }
- 10.18 Rectangle *rptr;
- 10.19 cout << rptr->length << endl << rptr->width << endl;
- 10.20 B

## 第 11 章

- 11.1 每个类对象（类的一个实例）都有该类实例成员变量的自己的副本。但是，如果类的成员变量是 static，则内存中只存在该变量的一个副本。该类的所有对象都可以访问该变量。
- 11.2 在类声明之外
- 11.3 在之前
- 11.4 静态成员函数不能访问实例成员，除非它们显式指定类的一个对象。
- 11.5 在创建类的任何实例之前，可以调用静态成员函数。
- 11.6 不可以，但它可以访问类 X 的所有成员，就像它是一个成员一样。
- 11.7 类 X

- 11.8 一个对象的每个成员都会被复制到同类另一个对象的对应成员中。
- 11.9 当使用 = 运算符将一个对象复制到另一个对象时，以及当使用另一个对象的数据初始化一个对象时
- 11.10 当对象包含指向动态分配内存的指针时
- 11.11 当使用另一个对象的数据初始化对象时，当对象按值作为参数传递给函数时，以及当对象按值返回时。
- 11.12 成员函数与类同名，没有返回类型，并且有一个指向与类相同类型的单个引用参数。
- 11.13 它执行成员逐个赋值。

```cpp
Pet::operator=(const Pet);
```

```cpp
dog.operator=(cat);
```

- 11.16 它不能用于多重赋值语句或其他表达式。
- 11.17 它是一个内置指针，可供类的实例成员函数使用，始终指向进行函数调用的类的实例。
- 11.18 实例成员函数
- 11.19 cat 正在调用 operator+ 函数。tiger 作为参数传递。
- 11.20 该运算符以后缀模式使用。
- 11.21 它们应始终返回布尔值。
- 11.22 该对象可以直接与 cin 等输入流和 cout 等输出流一起使用。
- 11.23 应按引用返回 ostream 对象。
- 11.24 应按引用返回 istream 对象。
- 11.25 运算符函数必须声明为友元。

```cpp
list1.operator[](25);
```

- 11.27 表达式中运算符右侧出现名称的对象
- 11.28 因此，使用重载运算符的语句可以用于其他表达式
- 11.29 后缀版本有一个虚拟参数。

```cpp
#include <string>
#include <vector>
using namespace std;
class Trans
{
    vector<string> numerals
    {
        "zero", "one", "two", "three", "four", "five",
        "six", "seven", "eight", "nine", "ten"
    };
public:
    int operator[](string num_str)
    {
        for (int k = 0; k < numerals.size(); k++)
        {
            if (numerals[k] == num_str)
            {
                return k;
            }
        }
        return -1;
    }
    string operator()(int i, int j)
    {
        string concat_values;
        for (int k = i; k <= j; k++)
        {
            concat_values = concat_values + numerals[k];
        }
        return concat_values;
    }
};

int main(int argc, char** argv)
{
    Trans trans;

    // Output some values
    cout << "seven : " << trans["seven"] << endl;
    cout << "three : " << trans["three"] << endl;

    // Output concatenations of items 3..7
    cout << trans(3, 7) << endl;

    return 0;
}
```

- 11.31 右值引用是对临时对象或内存位置的引用。
- 11.32 类型后紧跟双和号 &&。
- 11.33 移动赋值将资源从源转移到赋值的目标，而复制赋值在目标处创建资源的副本。
- 11.34 函数对象是重载函数调用运算符的类的对象。
- 11.35 函数调用运算符。
- 11.36 Lambda 表达式表示一个类的对象，该类的唯一成员是函数调用运算符。
- 11.37 对象会自动转换为其他类型。这确保了对象的数据被正确转换。

