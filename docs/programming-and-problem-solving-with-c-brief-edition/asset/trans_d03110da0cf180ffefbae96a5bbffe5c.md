

通过检查 minIndex 是否等于 passCount 来决定是否交换。由于此比较会在外层循环的每次迭代中进行，因此不检查这种可能性并偶尔与自身交换某物更高效。如果要排序的组件比简单数字复杂得多，我们可能会重新考虑这一决定。

此算法将组件排序为升序。若要将其排序为降序，我们将扫描最大值而非最小值。为此，我们只需将内层循环中的关系运算符从 < 改为 >。当然，使用此新算法时，minIndex 不再是合适的标识符，应将其改为 maxIndex。

## 搜索

搜索是逐个检查数组中的值以查找特定值的过程。这种算法称为顺序搜索或线性搜索，因为它从数组的开头开始，一直持续到找到该值或确定该值不在数组中。因此，循环必须具有复合条件：找到该值或该值不存在。之前我们对数字进行了排序，为了变换一下，让我们来搜索单词（字符串）。

```
Search(in words, aWord, numWords)
Return value: Boolean

Set index to 0
WHILE index < numWords AND words[index] != aWord
Increment index
Return index < numWords
```

要了解 While 循环及其后续语句的工作原理，让我们看看两种可能性：aWord 在数组中或不在数组中。如果 aWord 在数组中，当表达式 index < numWords 为真且表达式 words[index] != aWord 为假时，循环终止。循环退出后，如果表达式 index < numWords 为真，则表示找到了 aWord 并返回 true。如果 aWord 不在数组中，当表达式 index < numWords 为假时循环终止——即当 index 等于 numWords 时。因此，在这种情况下，false 作为函数返回值被返回。

以下驱动程序从文件中读取单词并提示用户输入一个单词。程序调用函数 Search 并报告该单词是否在文件中。

```
//****************************************************
// This program reads words from a file, storing
// them into an array. The user is prompted to
// enter a word. The program reports whether
// the word was in the array of words.
//****************************************************
#include <iostream> // For cout, endl
#include <fstream> // For ifstream
#include <string> // For string class
using namespace std;
bool Search(string words[], int numWords, string aWord);
// Post: Returns true if aWord is in words; false otherwise
int main ()
{
ifstream inFile;
inFile.open("Words.in");
string words[30];
int numWords = 0;
string aWord;
inFile >> words[0];
while (inFile)
{
numWords++;
inFile >> words[numWords];
}
cout << "Enter a word: enter Quit to stop processing" << endl;
cin >> aWord;
while (aWord != "Quit")
{
if (Search(words, numWords, aWord))
cout << aWord << " was found" << endl;
else
cout << aWord << " was not found" << endl;
cout << "Enter a word: enter Quit to stop processing" << endl;
cin >> aWord;
}
return 0;
}
//**********************************************************************
bool Search(string words[], int numWords, string aWord)
// Sequential search is used
{
int index = 0;
while (index < numWords && words[index] != aWord)
index++;
return index < numWords;
}
```

Words.in

```
red
blue
gold
yellow
black
silver
purple
green
violet
orange
white
```

Output:

```
Enter a word: enter Quit to stop processing
green
green was found
Enter a word: enter Quit to stop processing
gray
gray was not found
Enter a word: enter Quit to stop processing
red
red was found
Enter a word: enter Quit to stop processing
white
white was found
Enter a word: enter Quit to stop processing
Quit
```

本章前面，我们建议将数组和有效数据项的数量绑定到一个记录中，并将记录作为参数传递给处理数组的函数。在此例中，我们并未这样做，以使算法更易于阅读。练习中要求你修改这些函数。

## 11.10 动态数据

在第9章中，我们描述了C++中的两类程序数据：静态数据和自动数据。任何全局变量都是静态的，任何显式声明为static的局部变量也是如此。静态变量的生存期是整个程序的生存期。相比之下，自动变量——即未声明为static的局部变量——在控制到达其声明时分配（创建），在控制退出变量声明所在的块时释放（销毁）。

借助指针，C++提供了第三类程序数据：动态数据。动态变量不是通过普通变量声明来声明的；相反，它们在执行时通过两个特殊运算符 new 和 delete 显式分配和释放。当程序需要额外变量时，它使用 new 来分配该变量。当程序不再需要该变量时，它使用 delete 来释放它。因此，动态变量的生存期是 new 执行与 delete 执行之间的时间。能够在执行时创建新变量的优势显而易见：我们不必创建比实际需要更多的变量。

> 动态数据 程序执行期间通过特殊操作创建的变量。在C++中，这些操作是 new 和 delete

### 分配动态数据

new 操作有两种形式，一种用于分配单个变量，另一种用于分配数组。以下是语法模板：

```
AllocationExpression
{ new DataType
 new DataType [ IntExpression ] }
```

第一种形式用于创建类型为 DataType 的单个变量。第二种形式创建一个元素类型为 DataType 的数组；所需的数组元素数量由 IntExpression 给出。

以下示例演示了 new 操作的两种形式：

```
int* intPtr;
int* intArray;
```

| intPtr = new int; | 创建类型为 int 的变量并将其地址存储到 intPtr 中。 |
| intArray = new int[6]; | 创建一个六元素 int 数组并将数组的基地址存储到 intArray 中。 |

通常，new 运算符执行两项操作：它创建指定类型的未初始化变量（或数组），并返回该变量（或数组的基地址）的地址。正是这个地址被存储到指针变量中。但是，如果计算机系统用于存储动态数据的空间已耗尽，程序将随错误消息终止。

自由存储（堆） 用于动态数据分配和释放的内存位置池。

由 new 创建的变量据说驻留在自由存储（或堆）上，这是为动态变量预留的内存区域。new 运算符从自由存储中获取一块内存，正如我们将看到的，delete 运算符将其返回到自由存储。

动态变量没有名称，无法直接寻址。相反，必须通过 new 运算符返回的指针间接寻址。以下是创建动态数据并通过指针访问数据的示例。

```
int* intPtr; // Defines an int pointer variable
intPtr = new int; // Creates a new int variable and stores its
// address in intPtr

PatientRec* patientPtr = new PatientRec; // Defines a PatientRec
// pointer variable, creates a new variable
// of type PatientRec, and stores its address in
// the PatientRec pointer variable

PatientRec* patientArray = new PatientRec[4];
// Defines an array of 4 variables of type
// PatientRec and stores the base address into
// patientArray

*intPtr = 250;

patientPtr->idNum = 3245; // Stores 250 into variable whose address
// is in intPtr
patientPtr->height = 64; // Sets idNum field of the patientRec struct
// whose address is in patientPtr to 3245
patientPtr->weight = 114; // Sets height field to 64
patientArray[3] = *patientPtr; // Stores what patientPtr points
// to in patientArray[3]
patientArray[3].weight = 120; // Changes weight field of
// patientArray[3] to 120
```

图 11.19 显示了执行此代码段后的内存情况。请注意，patientPtr 所指向的结构体的内容未被更改。patientPtr 所指向的内容被存储在数组中，而不是指针的副本。

### 释放动态数据

动态数据可以（并且应该）在程序执行期间不再需要时随时销毁。内置运算符 delete 用于销毁动态变量。delete 操作有两种形式：一种用于删除单个变量，另一种用于删除数组。

### 释放表达式

```
delete Pointer
delete [] Pointer
```

