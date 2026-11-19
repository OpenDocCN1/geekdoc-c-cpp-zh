
被 `Circle` 类的所有对象共享，因此被声明为静态。不依赖于特定实例的函数应定义为静态函数。例如，`Circle` 中的 `getNumberOfObjects` 函数不与任何特定实例绑定，因此被定义为静态函数。

始终从类名（而非对象）引用静态变量和函数，以提高可读性并避免错误。

构造函数始终会被调用，因为它用于创建特定实例。静态变量或函数可以从实例函数中调用，但实例变量或函数不能从静态函数中调用。

### 10.31 描述类设计准则。

## 关键术语

| 术语 | 页码 | 术语 | 页码 |
|------|------|------|------|
| 聚合 | 418 | 实例函数 | 406 |
| 组合 | 418 | 实例变量 | 406 |
| 常量函数 | 414 | 多重性 | 418 |
| has-a 关系 | 418 | 静态函数 | 406 |
| 实例数据字段 | 406 | 静态变量 | 406 |

## 章节摘要

- 1. C++ `string` 类封装了一个字符数组，并提供许多用于处理字符串的函数，例如 `append`、`assign`、`at`、`clear`、`erase`、`empty`、`length`、`c_str`、`compare`、`substr`、`find`、`insert` 和 `replace`。
- 2. C++ 支持运算符（`[]`、`=`、`+`、`+=`、`<<`、`>>`、`==`、`!=`、`<`、`<=`、`>`、`>=`）来简化字符串操作。
- 3. 可以使用 `cin` 读取以空白字符结尾的字符串，并使用 `getline(cin, s, delimiterCharacter)` 读取以指定分隔符字符结尾的字符串。
- 4. 可以按值或按引用将对象传递给函数。出于性能考虑，推荐按引用传递。
- 5. 如果函数不更改传递的对象，请将对象参数定义为常量引用参数，以防止对象数据被意外修改。
- 6. 实例变量或函数属于类的一个实例。其使用与单个实例相关联。
- 7. 静态变量是同一类所有实例共享的变量。
- 8. 静态函数是无需使用实例即可调用的函数。
- 9. 类的每个实例都可以访问类的静态变量和函数。但是，为了清晰起见，最好使用 `ClassName::staticVariable` 和 `ClassName::functionName(arguments)` 调用静态变量和函数。
- 10. 如果函数不更改对象的数据字段，请将函数定义为常量以防止错误。
- 11. 常量函数不会更改任何数据字段的值。
- 12. 可以通过在函数声明末尾放置 const 修饰符来指定成员函数为常量。
- 13. 面向对象方法将过程式范式的强大功能与一个额外维度相结合，该维度将数据与操作集成到对象中。
- 14. 过程式范式侧重于设计函数。面向对象范式将数据和函数耦合在一起形成对象。
- 15. 使用面向对象范式进行的软件设计侧重于对象及对对象的操作。
- 16. 一个对象可以包含另一个对象。两者之间的关系称为组合。
- 17. 类设计的一些准则包括内聚性、一致性、封装性、清晰性和完整性。

## 测验

在 www.cs.armstrong.edu/liang/cpp3e/quiz.html 在线回答本章的测验。

## 编程练习

第 10.2–10.6 节

### *10.1（变位词）

编写一个函数来检查两个单词是否为变位词。如果两个单词包含相同的字母（顺序可任意），则它们是变位词。例如，“silent”和“listen”是变位词。函数头如下：

```
bool isAnagram(const string& s1, const string& s2)
```

编写一个测试程序，提示用户输入两个字符串并检查它们是否为变位词。以下是示例运行：

```
Enter a string s1: silent [Enter]
Enter a string s2: listen [Enter]
silent and listen are anagrams
```

```
Enter a string s1: split [Enter]
Enter a string s2: lisp [Enter]
split and lisp are not anagrams
```

### *10.2（公共字符）

使用以下函数头编写一个函数，返回两个字符串的公共字符：

```
string commonChars(const string& s1, const string& s2)
```

编写一个测试程序，提示用户输入两个字符串并显示它们的公共字符。以下是一些示例运行：

```
Enter a string s1: abcd [Enter]
Enter a string s2: aeacaten [Enter]
The common characters are ac
```

```
Enter a string s1: abcd [Enter]
Enter a string s2: efg [Enter]
No common characters
```

### 10.3（生物信息学：查找基因）

生物学家使用 A、C、T 和 G 字母序列来建模基因组。基因是基因组的一个子串，在三元组 ATG 之后开始，在三元组 TAG、TAA 或 TGA 之前结束。此外，基因字符串的长度是 3 的倍数，且基因不包含任何三元组 ATG、TAG、TAA 和 TGA。编写一个程序，提示用户输入基因组并显示基因组中的所有基因。如果在输入序列中未找到基因，则显示未找到基因。以下是示例运行：

```
Enter a genome string: TTATGTTTTAAGGATCGGCCGTTAGTT [Enter]
TTT
GGGTCGT
```

```
Enter a genome string: TGTGTGTATAT [Enter]
no gene is found
```

### 10.4（对字符串中的字符进行排序）

使用以下函数头编写一个函数，返回排序后的字符串：

```
string sort(string& s)
```

编写一个测试程序，提示用户输入一个字符串并显示新的排序后的字符串。以下是程序的示例运行：

```
Enter a string s: silent [Enter]
The sorted string is eilnst
```

### 10.5（检查回文）

编写以下函数来检查字符串是否为回文（假设字母不区分大小写）：

```
bool isPalindrome(const string& s)
```

编写一个测试程序，读取一个字符串并显示它是否为回文。以下是一些示例运行：

```
Enter a string s: AbA [Enter]
Aba is a palindrome
```

```
Enter a string s: AcBa [Enter]
Acba is not a palindrome
```

### 10.6（统计字符串中的元音字母）

编写 countVowels 函数，使用 string 类统计元音字母的数量，如下所示：
int countVowels(const string & s)

编写一个测试程序，提示用户输入一个字符串，调用 countVowels 函数并显示字符串中元音字母的总数。

### 10.7（统计整数中每个数字的出现次数）

使用以下函数头编写 countDigits 函数以统计每个数字的出现次数：
void countDigits(const int & number, int dArray[], int size)
其中 size 是 dArray 数组的大小。在此情况下，它是 10，用于存储十个数字（即 0 到 9）的计数。

编写一个测试程序，提示用户输入一个整数，调用 countDigits 函数，并显示给定整数中每个数字的计数。

### 10.8（金融应用：货币单位）

重写清单 2.12 ComputeChange.cpp，以修复将 float 值转换为 int 值时可能出现的精度丢失问题。以字符串形式输入，例如 "11.56"。您的程序应提取小数点前的美元金额和小数点后的美分金额。

### 10.9（猜测首府）

编写一个程序，反复提示用户输入一个州的首府。在收到用户输入后，程序会报告答案是否正确。示例运行如下所示：

```
What is the capital of Alabama? Montgomery [Enter]
Your answer is correct.
What is the capital of Alaska? Anchorage [Enter]
The capital of Alaska is Juneau
```

假设五十个州及其首府存储在一个二维数组中，如图 10.18 所示。程序提示用户输入十个州的首府，并显示正确答案的总数。

| 阿拉巴马州 | 蒙哥马利 |
|-----------|----------|
| 阿拉斯加州 | 朱诺 |
| 亚利桑那州 | 凤凰城 |
| ... | ... |

图 10.18 一个二维数组存储州及其首府。

## 第 10.7 节

### 10.10（MyInteger 类）

设计一个名为 MyInteger 的类。该类包含以下内容：

- 一个名为 value 的 int 数据字段，用于存储此对象表示的 int 值。
- 一个构造函数，用于为指定的 int 值创建 MyInteger 对象。
- 一个常量 get 函数，用于返回 int 值。
- 常量函数 isEven()、isOdd()、isPrime()，如果值分别为偶数、奇数或质数，则返回 true。
- 静态函数 isEven(int)、isOdd(int)、isPrime(int)，如果指定的值分别为偶数、奇数或质数，则返回 true。

![](img/ee1edca5e149dc7b6a059a942086b278_431_0.png)
