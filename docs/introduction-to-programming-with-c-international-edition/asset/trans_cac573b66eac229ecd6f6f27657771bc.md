

## 国际版

![](img/a3e51f581794c1a71fc8822a36605679_0_0.png)

## C++程序设计导论

第三版

Y. Daniel Liang

始终学习

皮尔逊

## 在线访问

感谢您购买《C++程序设计导论（第三版）》的新书。您的教材包含六个月预付费访问本书配套网站的权限。此预付订阅为您提供以下学生支持区域的完整访问权：

- 视频笔记
- 网络章节
- 学生补充材料

请用硬币刮开涂层，揭示您的学生访问代码。请勿使用刀或其他尖锐物体，以免损坏代码。

首次访问《C++程序设计导论（第三版）》配套网站时，您需要使用一台联网并安装了浏览器的计算机进行在线注册。该过程只需几分钟，且只需完成一次。

1. 访问 www.pearsoninternationaleditions.com/liang
2. 单击“配套网站”。
3. 单击“注册”按钮。
4. 在注册页面上，输入刮开涂层下方的学生访问代码*。不要输入破折号。您可以使用小写或大写字母。
5. 按照屏幕上的说明操作。如果在在线注册过程中随时需要帮助，只需单击“需要帮助？”图标。
6. 一旦确认您的个人登录名和密码，即可开始使用《C++程序设计导论》配套网站！

**注册后登录：**

您只需为该配套网站注册一次。之后，您可以随时在 www.pearsoninternationaleditions.com/liang 登录，出现提示时提供您的登录名和密码即可。

*重要：访问代码只能使用一次。该订阅在激活后有效期为六个月，且不可转让。如果此访问代码已被揭示，可能不再有效。*

## C++快速参考

```
if Statements
if (condition)
{
   statements;
}

if (condition)
{
   statements;
}
else
{
   statements;
}

if (condition1)
{
   statements;
}
else if (condition2)
{
   statements;
}
else
{
   statements;
}
```

```
switch Statements
switch (intExpression)
{
   case value1:
      statements;
      break;
   ...
   case valuen:
      statements;
      break;
   default:
      statements;
}
```

```
Array/Initializer
int list[10];
int list[] = {1, 2, 3, 4};

Multidimensional Array/Initializer
int list[10][15];
int list[2][2] = {{1, 2}, {3, 4}};
```

```
Dynamic Memory Creation/Deletion
int* p1 = new int;
int* p2 = new int[10];
delete p1;
delete [] p2;
```

```
Loop Statements
while (condition)
{
   statements;
}

do
{
   statements;
} while (condition);

for (init; condition; adjustment)
{
   statements;
}
```

### 常用函数
- time(0) 返回当前时间
- srand(seed) 为生成随机数设置新种子
- rand() 返回一个随机整数
- pow(a, b) 返回 a^b

### 字符函数
- isdigit(c) 如果 c 是数字则返回 true。
- isalpha(c) 如果 c 是字母则返回 true。
- isalnum(c) 如果 c 是字母或数字则返回 true。
- islower(c) 如果 c 是小写字母则返回 true。
- isupper(c) 如果 c 是大写字母则返回 true。
- tolower(c) 返回 c 的小写形式。
- toupper(c) 返回 c 的大写形式。

### C字符串函数
- strlen 返回字符串长度
- strcpy 复制字符串
- strcat 连接两个字符串
- strcmp 比较两个字符串
- atol 将字符串转换为长整型值
- itoa 将整数转换为字符串

### string 类成员函数
- append 向字符串追加新内容
- insert 向字符串插入新内容
- at 从字符串中检索字符
- [] 字符串下标运算符
- length 返回字符串的长度，
- substr 从字符串中返回一个子字符串

## 在线访问

感谢您购买《C++程序设计导论（第三版）》的新书。您的教材包含六个月预付费访问本书配套网站的权限。此预付订阅为您提供以下学生支持区域的完整访问权：

- 视频笔记
- 网络章节
- 学生补充材料

请用硬币刮开涂层，揭示您的学生访问代码。请勿使用刀或其他尖锐物体，以免损坏代码。

首次访问《C++程序设计导论（第三版）》配套网站时，您需要使用一台联网并安装了浏览器的计算机进行在线注册。该过程只需几分钟，且只需完成一次。

1. 访问 www.pearsoninternationaleditions.com/liang
2. 单击“配套网站”。
3. 单击“注册”按钮。
4. 在注册页面上，输入刮开涂层下方的学生访问代码*。不要输入破折号。您可以使用小写或大写字母。
5. 按照屏幕上的说明操作。如果在在线注册过程中随时需要帮助，只需单击“需要帮助？”图标。
6. 一旦确认您的个人登录名和密码，即可开始使用 C++程序设计导论 配套网站！

## 注册后登录：

您只需为该配套网站注册一次。之后，您可以随时在 www.pearsoninternationaleditions.com/liang 登录，出现提示时提供您的登录名和密码即可。

*重要：访问代码只能使用一次。该订阅在激活后有效期为六个月，且不可转让。如果此访问代码已被揭示，可能不再有效。*

## if 语句

```
if (condition)
{
    statements;
}
if (condition)
{
    statements;
}
else
{
    statements;
}
if (condition1)
{
    statements;
}
else if (condition2)
{
    statements;
}
else
{
    statements;
}
```

## switch 语句

```
switch (intExpression)
{
    case value1:
        statements;
        break;
    ...
    case valueN:
        statements;
        break;
    default:
        statements;
}
```

## 数组/初始化器

```
int list[10];
int list[] = {1, 2, 3, 4};
```

## 多维数组/初始化器

```
int list[10][15];
int list[2][2] = {{1, 2}, {3, 4}};
```

## 动态内存创建/删除

```
int* p1 = new int;
int* p2 = new int[10];
delete p1;
delete [] p2;
```

## 循环语句

```
while (condition)
{
    statements;
}
do
{
    statements;
} while (condition);
for (init; condition; adjustment)
{
    statements;
}
```

## 常用函数
- time(0) 返回当前时间
- srand(seed) 为生成随机数设置新种子
- rand() 返回一个随机整数
- pow(a, b) 返回 a^b

## 字符函数
- isdigit(c) 如果 c 是数字则返回 true。
- isalpha(c) 如果 c 是字母则返回 true。
- isalnum(c) 如果 c 是字母或数字则返回 true。
- islower(c) 如果 c 是小写字母则返回 true。
- isupper(c) 如果 c 是大写字母则返回 true。
- tolower(c) 返回 c 的小写形式。
- toupper(c) 返回 c 的大写形式。

## C字符串函数
- strlen 返回字符串长度
- strcpy 复制字符串
- strcat 连接两个字符串
- strcmp 比较两个字符串
- atol 将字符串转换为长整型值
- itoa 将整数转换为字符串

## string 类成员函数
- append 向字符串追加新内容
- insert 向字符串插入新内容
- at 从字符串中检索字符
- [] 字符串下标运算符
- length 返回字符串的长度，
- substr 从字符串中返回一个子字符串

![](img/a3e51f581794c1a71fc8822a36605679_5_0.png)

## 投入编程

通过练习的力量和即时的个性化反馈，MyProgrammingLab 提升您的表现。

国际版由 Anisha Sharma 贡献

## MyProgrammingLab™

了解更多信息，请访问 www.myprogramminglab.com

本页故意留空

