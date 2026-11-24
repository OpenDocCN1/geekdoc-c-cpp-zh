

到目前为止，你可能已经注意到，C++ 语言中的 & 符号有多种含义。为避免错误，识别这些不同含义至关重要。下表总结了 & 符号的不同用法。请注意，前缀运算符位于其操作数之前，中缀运算符位于其操作数之间，后缀运算符位于其操作数之后。

| 位置 | 用法 | 含义 |
|---|---|---|
| 前缀 | &Variable | 取地址运算 |
| 中缀 | Expression & Expression | 按位与运算（参见附录 B） |
| 中缀 | Expression && Expression | 逻辑与运算 |
| 后缀 | DataType& | 数据类型（具体来说，是引用类型）例外：要声明两个引用类型的变量，& 必须附加到每个变量名：int &var1, &var2; |

## 问题解决案例研究

### 文本风格分析

问题：本章前面，我们重写了“富有的叔叔”案例研究程序，将模块实现为函数。原始程序的案例研究后续练习引起了你的兴趣，因此你决定修改并增强该程序。你不再计算字符组的百分比，而是只显示计数。你还将确定平均单词长度和平均句子长度。因为你刚学过枚举类型，所以你决定使用这些构造重新设计。

讨论：第 7 章中案例研究后续练习的答案表明，新行数、标点符号和空格的数量可以很好地近似单词数量。但是，如果这些字符连续出现，则只应将第一个计为单词结束符号。你可以使用一个布尔变量 endOfWord，在找到单词结束符号时将其设置为 true。仅当 endOfWord 为 false 时才应递增单词计数器，之后将 endOfWord 设置为 true。读取字母数字字符时，将 endOfWord 设置为 false。

输入：从键盘读取文件名的文件上的文本。

输出：一个表格，给出从键盘读取文件名的文件，显示以下值：

- 字母数字字符总数
- 大写字母数量
- 小写字母数量
- 数字数量
- 被忽略的字符数量
- 单词数量
- 句子数量
- 平均单词长度
- 平均句子长度

main 和 OpenFiles 模块与软件维护案例研究中的修改版本几乎相同。将要更改的是 IncrementCounters 模块。

### 增加计数器

在“富有的叔叔”程序中，你使用 If 和 Switch 语句的组合来确定字符属于哪个类别。在修订版程序中，你将使用带有枚举类型标签的 Switch 语句。类别包括大写、小写、数字、单词结束、句子结束和忽略。

```
enum Features { UPPER, LOWER, DIGIT, EOW, EOS, IGNORE };
```

此模块是必须设置 endOfWord 开关的地方。声明时应将其设置为 false，找到单词结束符号时设置为 true，读取字母数字字符时重置为 false。为使此过程正常工作，endOfWord 必须标记为静态变量。请回顾，静态变量是一个局部变量，它在调用之间保持其值。

```
IncrementCounters (in/out: counters, character) Level 1
Set (static) endOfWord to false
SWITCH (Decode(character))
UPPER : Set endOfWord to false
Increment counters.uppercase
LOWER : Increment lowercase
Set endOfWord to false
DIGIT : Increment digits
Set endOfWord to false
EOW : IF NOT endOfWord
Increment word
Set endOfWord to true;
EOS: Increment sentence
IGNORE: Increment ignore
```

解码：此模块接受一个字符，并返回其所属类别的枚举类型。我们可以使用原始版本算法的一部分，添加单词结束和句子结束的代码。

```
Decode(in: character)
Out: function value—Features
If Isupper(character)
Return UPPER
ELSE IF Islower(character)
Return LOWER
ELSE IF Isdigit(character)
Return DIGIT
ELSE
SWITCH (character)
    case '?':
    case '!': return EOS
    case '.':
    case ',':
    case ':':
    case ';':
    case '\n': return EOW
    Return IGNORE
```

请注意，可以在最后一个 else 子句中使用 Switch 语句，因为字符可以用作 case 标签。如果前两个都不匹配，控制流将进入第三个 case，该 case 旁边有一个 return，导致执行跳转到 Switch 语句的末尾。第四到第七个 case 标签也是如此，它们流入最后一个 case 标签，该标签旁边也有一个 return。

查看此算法时，你会意识到句子结束标记也是单词结束标记！是的，你还希望保持计数分开。你决定在 CalculateAndPrint 模块中处理此问题，方法是将句子数量加到单词数量中。

### CalculateAndPrint (in/out: table, in: counters) 第 1 级

```
Set totalAlphaNum to counters.uppercase + counters.lowercase + counters.digit;
Print on table "Total number of alphanumeric characters: " totalAlphaNum
Print on table "Number of uppercase letters: " counters.uppercase
Print on table "Number of lowercase letters: " counters.lowercase
Print on table "Number of digits: " counters.digit
Print on table "Number of characters ignored: " counters.ignore

Set counters.word to counters.word + counters.sentence

Print on table "Number of words: " counters.word
Print on table "Number of sentences: " counters.sentence
Print on table "Average word length: " float((totalAlphaNum)/counters.word)
Print on table "Average sentence length: " float((counters.word)/counters.sentence)
```

"CalculateAndPrint" 有点长。我们将该函数命名为 PrintTable 代替。

## 模块结构图

![](img/2f70687b46b1c97cd2f65c31b526af4b_530_0.png)

// Style Program
// The program calculates number of words, average word length,
// number of sentences, average sentence length, number of
// uppercase letters, number of lowercase letters, and number of
// digits in a file of text.
///////////////////////////////////////////////////////////////
#include <fstream>
#include <iostream>
#include <iomanip>
#include <cctype>

using namespace std;

enum Features { UPPER, LOWER, DIGIT, IGNORE, EOW, EOS };

struct Counters
{
    int uppercase;
    int lowercase;
    int digit;
    int word;
    int sentence;
    int ignore;
};

// Function prototypes
void OpenFile(ifstream&);
// This function reads in a file name and opens the file.
// If the file is not found, an error code is returned

// Features Decode(char character);
// This function reads in the names of the input file and the
// output file and opens them for processing
void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter.
void PrintTable(Counters counters);
// Table is printed
void InitializeCounters(Counters& counters);
// This function prints the resulting count

int main()
{
    // Prepare files for reading and writing
    ifstream text;
    Counters counters;
    OpenFile(text);
    if (!text)
    {
        cout << "Files did not open successfully." << endl;
        return 1;
    }

    InitializeCounters(counters);
    char character;                       // Input character
    text.get(character);                  // Input one character
    do                                    // Process each character
    {
        IncrementCounters(counters, character);
        text.get(character);              // Input one character
    } while (text);

    PrintTable(counters);
    text.close();
    return 0;
}
////////////////////////////////////////////////////////////////////////
// Features Decode(char character)
// This function examines the character and returns its type
Features Decode(char character)
{
    if (isupper(character))
        return UPPER;
    else if (islower(character))
        return LOWER;
    else if (isdigit(character))
        return DIGIT;

