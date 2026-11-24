

## 递增计数器

在“富有的叔叔”程序中，你使用了 If 和 Switch 语句的组合来确定字符属于哪个类别。在修订后的程序中，你将使用带有枚举类型标签的 Switch 语句。类别包括大写、小写、数字、单词结束、句子结束和忽略。

```
enum Features {UPPER, LOWER, DIGIT, EOW, EOS, IGNORE};
```

此模块是设置 endOfWord 开关的位置。声明时应将其设置为 false，在找到单词结束符号时设置为 true，在找到字母数字字符时重置为 false。为了使此过程正常工作，endOfWord 必须标记为静态变量。请回顾，静态变量是一个局部变量，它在调用之间保持其值。

### IncrementCounters (输入/输出：counters, character)

级别 1

```
Set (static) endOfWord to false
SWITCH (Decode(character))
UPPER: Increment counters uppercase
       Set endOfWord to false
LOWER: Increment lowercase
       Set endOfWord to false
DIGIT: Increment digit
       Set endOfWord to false
       IF NOT endOfWord
EOW:   Increment word
       Set endOfWord to true;
EOS:   Increment sentence
IGNORE: Increment ignore
```

### DECODE

DECODE：此模块接受一个字符并返回其所属类别的枚举类型。我们可以使用原始版本算法的一部分，添加单词结束和句子结束的代码。

```
Decode(In: character)
Out: function value—Features
```

```
IF isupper(character)
    Return UPPER
ELSE IF islower(character)
    Return LOWER
ELSE IF isdigit(character)
    Return DIGIT
ELSE
    SWITCH (character)
    '.':
    '?':
    '!': return EOS
    ',':
    ';':
    ':':
    '"':
    '\n': return EOW;
    Return IGNORE;
```

请注意，Switch 语句可以用于最后一个 else 子句，因为字符可以用作 case 标签。如果前两个都不匹配，控制流将进入第三个 case，该 case 旁边有一个 return，导致执行跳转到 Switch 语句的末尾。第四到第七个 case 标签也是如此，它们会贯穿到最后一个 case 标签，该标签旁边也有一个 return。

查看此算法时，你会意识到句子结束标记也是单词结束标记！然而，你也希望保持计数分开。你决定在模块 CalculateAndPrint 中解决这个问题，方法是将句子数添加到单词数中。

### CalculateAndPrint (输入/输出：table, 输入：counters)

级别 1

```
Set totalAlphaNum to counters.uppercase + counters.lowercase + counters.digit
```

```
Print on table “Total number of alphanumeric characters:” totalAlphaNum
Print on table “Number of uppercase letters:” counters.uppercase
Print on table “Number of lowercase letters:” counters.lowercase
Print on table “Number of digits:” counters.digit
Print on table “Number of characters ignored:” counters.ignore
```

```
Set counters.word to counters.word + counters.sentence
```

```
Print on table “Number of words:” counters.word
Print on table “Number of sentences:” counters.sentence
Print on table “Average word length:” float(totalAlphaNum)/counters.word
Print on table “Average sentence length:” float(counters.word)/counters.sentence
```

"CalculateAndPrint" 有点长。我们将该函数命名为 PrintTable 吧。

## 模块结构图

![](img/bd41361c8cd4e736eeb035c1237fbe0f_677_0.png)

// Style Program
// The program calculates number of words, average word length,
// number of sentences, average sentence length, number of
// uppercase letters, number of lowercase letters, and number of
// digits in a file of text.
//****************************************************************************
#include <fstream>
#include <iostream>
#include <iomanip>
#include <cctype>
using namespace std;
enum Features {UPPER, LOWER, DIGIT, IGNORE, EOW, EOS};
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

Features Decode(char character);
// This function reads in the names of the input file and the
// output file and opens them for processing
void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter.
void PrintTable(Counters counters);
// This function prints the resulting count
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
InitializeCounters(counters); // Input character
char character;
text.get(character); // Input one character
do
{ // Process each character
IncrementCounters(counters, character);
text.get(character); // Input one character
} while (text);
PrintTable(counters);
text.close();
return 0;
}

//********************************************************
Features Decode(char character)
{ // This function examines the character and returns its type
if (isupper(character))
return UPPER;
else if (islower(character))
return LOWER;
else if (isdigit(character))
return DIGIT;
else
switch (character)
{
case '.':
case '?':
case '!': return EOS;
case ',':
case ';':
case ':':
case '"':
case '\n': return EOW;
default: return IGNORE;
}
}

//////////////////////////////////////////////////////////////////
void OpenFile(ifstream& text)
{
    string inFileName;    // User-specified input file name
    cout << "Enter the name of the file to be processed" << endl;
    cin >> inFileName;
    text.open(inFileName.c_str());
    cout << "Analysis of characters on input file " << inFileName
         << endl << endl;
}

//////////////////////////////////////////////////////////////////
void PrintTable(Counters counters)
// Function PrintTable prints the percentages represented by each
// of the five categories
{
    int totalAlphaNum;
    totalAlphaNum = counters.uppercase + counters.lowercase
                    + counters.digit;

    // Print results to file cout
    cout << "Total number of alphanumeric characters: "
         << totalAlphaNum << endl;
    cout << "Number of uppercase letters: " << counters.uppercase
         << endl;
    cout << "Number of lowercase letters: " << counters.lowercase
         << endl;
    cout << "Number of digits: " << counters.digit << endl;
    cout << "Number of characters ignored: " << counters.ignore
         << endl;

    // Add number of end-of-sentence markers to the word count
    counters.word = counters.word + counters.sentence;

    // Write rest of results to file cout
    cout << "Number of words: " << counters.word << endl;
    cout << "Number of sentences: " << counters.sentence << endl;
    cout << "Average word length: " << fixed << setprecision(2)
         << static_cast<float>(totalAlphaNum)/ counters.word << endl;
    cout << "Average sentence length: " << fixed << setprecision(2)
     << static_cast<float>(counters.word) / counters.sentence << endl;
}

//////////////////////////////////////////////////////////////////
void IncrementCounters(Counters& counters, char character)
// This function examines character and increments the
// appropriate counter.
{
    static bool endOfWord = false;
    switch (Decode(character))
    {
    case UPPER : counters.uppercase++;
                 counters.word++;
                 endOfWord = false;
                 break;
    case LOWER : counters.lowercase++;
                 endOfWord = false;
                 break;
    case DIGIT : counters.digit++;
                 endOfWord = false;
                 break;
    case EOW   : if (endOfWord)
                 {
                     counters.word++;
                     endOfWord = true;
                 }
                 break;
    case EOS   : counters.sentence++;
                 break;
    case IGNORE: counters.ignore++;
                 break;
    }
}

//////////////////////////////////////////////////////////////////
void InitializeCounters(Counters& counters)
{
    counters.uppercase = 0;
    counters.lowercase = 0;
    counters.digit = 0;
    counters.word = 0;
    counters.sentence = 0;
    counters.ignore = 0;
}

## 测试

让我们取一段文本样本，手动计算统计信息，并将结果与程序输出进行比较。

## 输入

