

- 24. 编写语句，将以下数据存储在第 23 题中定义的变量中。
Wind Speed: 37 mph
Humidity: 32%
Fahrenheit temperature: 32 degrees
Centigrade temperature: 0 degrees

- 25. 编写一个名为 showReading 的函数。它应将一个 Reading 结构变量（参见第 23 题）作为其参数。该函数应在屏幕上显示变量的内容。

- 26. 编写一个名为 findReading 的函数。它应使用一个 Reading 结构引用变量（参见第 23 题）作为其参数。该函数应提示用户为结构的每个成员输入值。

- 27. 编写一个名为 getReading 的函数，它返回一个 Reading 结构（参见第 23 题）。该函数应提示用户为 Reading 结构的每个成员输入值，然后返回该结构。

- 28. 编写一个名为 recordReading 的函数。它应使用一个 Reading 结构指针变量（参见第 23 题）作为其参数。该函数应提示用户为参数所指向结构的每个成员输入值。

- 29. 使用结构指针运算符重写以下语句：
`(*rptr).windSpeed = 50;`

- 30. 使用结构指针运算符重写以下语句：
`(*strPtr).num = 10;`

- 31. 编写一个名为 Items 的联合的声明，包含以下成员：
alpha 一个字符
num 一个整数
bigNum 一个长整数
real 一个浮点数
接下来，编写一个 Items 联合变量的定义。

- 32. 编写一个匿名联合的声明，其成员与你在第 31 题中声明的联合相同。

- 33. 编写一条语句，将数字 452 存储在第 32 题中声明的匿名联合的 num 成员中。

- 34. 查看以下语句。
`enum Color { RED, ORANGE, GREEN, BLUE };`
A) 该语句声明的数据类型名称是什么？
B) 该类型的枚举常量是什么？
C) 编写一条语句，定义该类型的变量，并用一个有效的宠物值对其进行初始化。

- 35. 一家宠物店出售狗、猫、鸟和仓鼠。编写一个匿名枚举数据类型的声明，它可以表示商店出售的宠物类型。

## 判断正误

- 36. T F 结构或联合声明的右花括号后需要加分号。
- 37. T F 结构声明不定义变量。
- 38. T F 可以通过将结构变量传递给 cout 对象来显示结构变量的内容。
- 39. T F 结构变量不能初始化。
- 40. T F 在结构变量的初始化列表中，不必为所有成员提供初始值。
- 41. T F 可以在结构的初始化列表中跳过成员。
- 42. T F 以下表达式引用数组 carInfo 中的第 5 个元素：carInfo.model[5]
- 43. T F 结构数组可以初始化。
- 44. T F 结构变量不能作为另一个结构的成员。
- 45. T F 结构成员变量可以作为参数传递给函数。
- 46. T F 整个结构不能作为参数传递给函数。
- 47. T F 函数可以返回一个结构。
- 48. T F 当函数返回一个结构时，函数始终需要有一个局部结构变量来保存要返回的成员值。
- 49. T F 间接运算符的优先级高于点运算符。
- 50. T F 结构指针运算符不会自动解引用其左侧的结构指针。
- 51. T F 在联合中，所有成员都存储在不同的内存位置。
- 52. T F 联合的所有成员可以同时使用。
- 53. T F 可以定义联合数组。
- 54. T F 不能定义指向联合的指针。
- 55. T F 匿名联合没有名称。
- 56. T F 如果匿名联合在全局（所有函数之外）定义，则必须声明为 static。

## 查找错误

以下每个声明、程序和程序段都有错误。请尽可能多地找出错误。

```
struct
{
    int x;
    float y;
};
```

```
struct Values
{
    string name;
    int age;
};
```

- 59.
```
struct TwoVals
{
    int a, b;
}
int main ()
{
    TwoVals.a = 10;
    TwoVals.b = 20;
    return 0;
}
```

- 60.
```
#include <iostream>
using namespace std;
struct ThreeVals
{
    int a, b, c;
};
int main()
{
    ThreeVals vals = {1, 2, 3};
    cout << vals << endl;
    return 0;
}
```

- 61.
```
#include <iostream>
#include <string>
using namespace std;
struct names
{
    string first;
    string last;
};
int main ()
{
    names customer = "Smith", "Orley";
    cout << names.first << endl;
    cout << names.last << endl;
    return 0;
}
```

- 62.
```
struct FourVals
{
    int a, b, c, d;
};
int main ()
{
    FourVals nums = {1, 2 , 4};
    return 0;
}
```

- 63.
```
#include <iostream>
using namespace std;
struct TwoVals
{
    int a = 5;
    int b = 10;
};
int main()
{
    TwoVals v;
    cout << v.a << " " << v.b;
    return 0;
}
```

- 64.
```
struct TwoVals
{
    int a = 5;
    int b = 10;
};
int main()
{
    TwoVals varray[10];
    varray.a[0] = 1;
    return 0;
}
```

- 65.
```
struct TwoVals
{
    int a;
    int b;
};
TwoVals getVals()
{
    TwoVals.a = TwoVals.b = 0;
}
```

- 66.
```
struct ThreeVals
{
    int a, b, c;
};
int main ()
{
    TwoVals a, *sptr = nullptr;
    sptr = &a;
    *sptr.a = 1;
    return 0;
}
```

- 67.
```
#include <iostream>
using namespace std;
union Compound
{
    int x;
    float y;
};
int main()
{
 Compound u;
 u.x = 1000;
 cout << u.y << endl;
 return 0;
}
```

## 编程挑战

访问 www.myprogramminglab.com 在线完成许多这些编程挑战并获得即时反馈。

- 1. 电影数据

编写一个程序，使用名为 MovieData 的结构来存储关于电影的以下信息：

- 标题
- 导演
- 发行年份
- 运行时间（分钟）

程序应创建两个 MovieData 变量，在其成员中存储值，并依次将每个变量传递给一个函数，以清晰格式显示电影信息。

- 2. 电影利润

修改为编程挑战 1 编写的电影数据程序，添加两个额外成员来存储电影的制作成本和第一年收入。修改显示电影数据的函数，以显示标题、导演、发行年份、运行时间和第一年的盈亏。

- 3. 企业销售数据

编写一个程序，使用结构来存储公司分部的以下数据：

- 分部名称（如东、西、北、南）
- 第一季度销售额
- 第二季度销售额
- 第三季度销售额
- 第四季度销售额
- 全年总销售额
- 平均季度销售额

程序应使用此结构的四个变量。每个变量应代表以下企业分部之一：东、西、北、南。应提示用户输入每个分部四个季度的销售额。应计算每个分部的总销售额和平均销售额，并将其存储在每个结构变量的相应成员中。然后应在屏幕上显示这些数字。

输入验证：任何销售额均不接受负数。

### 解决天气统计问题

- 4. 天气统计

编写一个程序，使用结构来存储特定月份的以下天气数据：

- 总降雨量
- 最高温度
- 最低温度
- 平均温度

程序应包含一个由 12 个结构组成的数组，用于存储整年的天气数据。程序运行时，应提示用户输入每个月的数据。（应计算平均温度。）在所有月份的数据输入完成后，程序应计算并显示平均月降雨量、全年总降雨量、全年最高和最低温度（以及发生的月份），以及所有月平均温度的平均值。

*输入验证：仅接受介于 -100 至 +140 华氏度之间的温度。*

- 5. 天气统计修改

修改你为编程挑战 4 编写的程序，使其定义一个带有月份枚举常量（JANUARY、FEBRUARY 等）的枚举数据类型。程序应使用枚举类型遍历数组的元素。

- 6. 足球得分

编写一个程序，在结构中存储关于足球运动员的以下数据：

- 球员姓名
- 球员号码
- 球员得分

程序应保存一个包含 12 个此类结构的数组。每个元素对应球队中的一名不同球员。程序运行时，应提示用户输入每个球员的数据。然后应显示一个表格，列出每个球员的号码、姓名和得分。程序还应计算并显示球队获得的总积分。还应显示得分最多的球员的号码和姓名。

*输入验证：球员号码或得分不接受负值。*

- 7. 客户账户

编写一个程序，使用结构来存储客户账户的以下数据：

- 姓名
- 地址
- 城市、州和邮编
- 电话号码
- 账户余额
- 上次付款日期

