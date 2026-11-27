

## 程序 10-23

```
// This program lets the user enter a number. The
// dollarFormat function formats the number as
// a dollar amount.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
void dollarFormat(string &);

int main ()
{
   string input;

   // Get the dollar amount from the user.
   cout << "Enter a dollar amount in the form nnnnn.nn : ";
   cin >> input;
   dollarFormat(input);
   cout << "Here is the amount formatted:\n";
   cout << input << endl;
   return 0;
}

//******************************************************************
// Definition of the dollarFormat function. This function *
// accepts a string reference object, which is assumed *
// to hold a number with a decimal point. The function *
// formats the number as a dollar amount with commas and *
// a $ symbol. *
//******************************************************************

void dollarFormat(string &currency)
{
   int dp;
   dp = currency.find('.'); // Find decimal point
   if (dp > 3)
   {
      for (int x = dp - 3; x > 0; x -= 3)
         currency.insert(x, ",");
   }
   currency.insert(0, "$"); // Insert dollar sign
}
```

### 程序输出（示例输入以粗体显示）

请以 nnnnn.nn 的形式输入美元金额：1084567.89 [Enter]
以下是格式化后的金额：
$1,084,567.89

## 复习问题与练习

### 简答题

- 1. 在使用字符测试函数（如 `isalpha` 和 `isdigit`）的程序中，必须包含哪个头文件？
- 2. 在使用字符转换函数 `toupper` 和 `tolower` 的程序中，必须包含哪个头文件？
- 3. 假设 c 是一个 char 变量。执行以下每条语句后，c 中保存的值是什么？

| 语句 | c 的内容 |
|------|---------|
| c = toupper('a'); | _______ |
| c = toupper('B'); | _______ |
| c = tolower('D'); | _______ |
| c = toupper('e'); | _______ |

- 4. 查看以下代码。代码执行后，s 中将存储什么值？
  ```
  char name[10];
  int s;
  strcpy(name, "Jimmy");
  s = strlen(name);
  ```
- 5. 在使用字符串函数（如 `strlen` 和 `strcpy`）的程序中，必须包含哪个头文件？
- 6. 在使用字符串/数值转换函数（如 `atoi` 和 `atof`）的程序中，必须包含哪个头文件？
- 7. 在使用 `string` 类对象的程序中，必须包含哪个头文件？
- 8. 如何比较 `string` 类对象？

### 填空题

- 9. ______ 函数如果字符参数是大写，则返回真。
- 10. ______ 函数如果字符参数是字母表中的字母，则返回真。
- 11. ______ 函数如果字符参数是数字，则返回真。
- 12. ______ 函数如果字符参数是空白字符，则返回真。
- 13. ______ 函数返回其字符参数的大写等效字符。
- 14. ______ 函数返回其字符参数的小写等效字符。
- 15. 使用字符测试函数的程序中必须包含 ______ 文件。
- 16. ______ 函数返回字符串的长度。
- 17. 将两个字符串 ______ 意味着将一个字符串追加到另一个字符串。
- 18. ______ 函数连接两个字符串。
- 19. ______ 函数将一个字符串复制到另一个字符串。
- 20. ______ 函数在另一个字符串中查找字符串。
- 21. ______ 函数比较两个字符串。
- 22. ______ 函数最多从一个字符串向另一个字符串复制 n 个字符。
- 23. ______ 函数返回将字符串转换为整数后的值。
- 24. ______ 函数返回将字符串转换为长整数后的值。
- 25. ______ 函数返回将字符串转换为浮点数后的值。
- 26. ______ 函数将整数转换为字符串。

### 算法工作台

27. 以下 if 语句用于判断 choice 是否等于 'Y' 或 'y'。

```
if ( choice == 'Y' || choice == 'y' )
```

请使用 toupper 或 tolower 函数简化此语句。

28. 假设 input 是一个存放 C 字符串的 char 数组。编写代码，统计数组中包含字母字符的元素个数。

29. 查看以下数组定义。

```
char str[10];
```

假设 name 也是一个 char 数组，且存放一个 C 字符串。如果 name 中的 C 字符串不会太大而无法放入 str，则编写代码将 name 的内容复制到 str。

30. 查看以下语句。

```
char str[] = "237.89";
double value;
```

编写一条语句，将 str 中的字符串转换为 double 并将结果存储在 value 中。

31. 编写一个函数，接受指向 C 字符串的指针作为其参数。该函数应统计字符 'w' 在参数中出现的次数并返回该数字。

32. 假设 str1 和 str2 是 string 类对象。编写代码，如果两个对象包含相同的字符串，则显示 “它们相同！”。

### 判断题

- 33. T F 字符测试函数（如 isupper）接受字符串作为参数并测试字符串中的每个字符。
- 34. T F 如果 toupper 的参数已经是大写，则原样返回，不做任何更改。
- 35. T F 如果 tolower 的参数已经是小写，则会被意外转换为大写。
- 36. T F strlen 函数返回包含字符串的数组的大小。
- 37. T F 如果将字符串的起始地址传递给指针参数，可以假设从该地址到存放空终止符的字节之间的所有字符都是字符串的一部分。
- 38. T F 字符串处理函数接受作为参数指向字符串的指针（数组名或指针变量），或字符串字面量。
- 39. T F strcat 函数在执行连接之前会检查第一个字符串是否足够大以容纳两个字符串。
- 40. T F strcpy 函数会覆盖其第一个字符串参数的内容。
- 41. T F strcpy 函数对其第一个参数不执行边界检查。
- 42. T F “847” 和 847 之间没有区别。

### 查找错误

以下每个程序或程序段都有错误。请尽可能找出所有错误。

```
43. char str[] = "Stop";
   if (isupper(str) == "STOP")
       exit(0);
```

```
44. char numeric[5];
   int x = 123;
   numeric = atoi(x);
```

```
45. char string1[] = "Billy";
   char string2[] = "Bob Jones";
   strcat(string1, string2);
```

```
46. char x = 'a', y = 'a';
   if (strcmp(x, y) == 0)
       exit(0);
```

### 编程挑战

访问 www.myprogramminglab.com 在线完成许多编程挑战并获得即时反馈。

#### 1. 字符串长度

编写一个函数，返回一个整数，并接受指向 C 字符串的指针作为参数。该函数应统计字符串中的字符数并返回该数字。在一个简单的程序中演示该函数，该程序要求用户输入一个字符串，将其传递给函数，然后显示函数的返回值。

#### 2. 反向字符串

编写一个函数，接受指向 C 字符串的指针作为参数，并向后显示其内容。例如，如果字符串参数是 “Gravity”，则函数应显示 “ytivarG”。在一个程序中演示该函数，该程序要求用户输入一个字符串，然后将其传递给函数。

#### 3. 单词计数器

编写一个函数，接受指向 C 字符串的指针作为参数，并返回字符串中包含的单词数。例如，如果字符串参数是 “Four score and seven years ago”，则函数应返回数字 6。在一个程序中演示该函数，该程序要求用户输入一个字符串，然后将其传递给函数。字符串中的单词数应显示在屏幕上。可选练习：编写此函数的重载版本，接受 string 类对象作为其参数。

