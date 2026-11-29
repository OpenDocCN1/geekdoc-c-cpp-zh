

```
{
CExerciseDoc* pDoc = GetDocument();
ASSERT_VALID(pDoc);

CString Country("Cote d'Ivoire");
const char * Area = Country.GetBuffer(2);

pDC->TextOut(10, 10, Country);
pDC->TextOut(10, 30, Area);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_261_0.png)

如果要在检索缓冲区时指定要考虑的字符数，请使用 CString::GetBufferSetLength() 方法。其语法是：

```
LPTSTR GetBufferSetLength(int nNewLength);
```

nNewLength 参数指定缓冲区的新长度。

要声明一个只包含单个字符的 CString 变量，请使用以下构造函数：

```
CString(TCHAR ch, int nRepeat = 1);
```

字符可以包含在单引号之间。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
       CExerciseDoc* pDoc = GetDocument();
       ASSERT_VALID(pDoc);

       CString Letter('A');

       pDC->TextOut(20, 22, Letter);
}
```

如果要重复字符多次，可以传递第二个参数 nRepeat，其中包含 ch 字符必须重复的次数。以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
       CExerciseDoc* pDoc = GetDocument();
       ASSERT_VALID(pDoc);

       CString Letter('A');
       pDC->TextOut(20, 20, Letter);

       CString Character('$', 25);
       pDC->TextOut(20, 40, Character);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_262_0.png)

## 9.5 使用单个字符

### 9.5.1 字符索引

构成 CString 变量的字符或符号存储在字符数组中。要获取特定位置的字符或符号，可以使用方括号，方式与处理数组相同。之所以可能，是因为 CString 类加载了方括号运算符：

```
TCHAR operator []( int nIndex ) const;
```

与数组一样，CString 值的字符存储在基于 0 的索引中，这意味着第一个字符位于索引 0，第二个字符位于索引 1，以此类推。假设你有一个声明并初始化的字符串如下：

```
CString Capital("Antananarivo");
```

要获取此字符串的第 5 个字符，可以编写：

```
CString Fifth = Capital[4];
```

以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString Capital("Antananarivo");
    CString Fifth = Capital[4];

    pDC->TextOut(10, 20, Capital);
    pDC->TextOut(10, 40, Fifth);
}
```

除了方括号之外，要访问字符串中特定位置存储的字符，可以调用 GetAt()。其语法是：

```
TCHAR GetAt( int nIndex ) const;
```

以下是使用它的示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString Capital("Antananarivo");
    CString Fifth = Capital.GetAt(4);

    pDC->TextOut(10, 20, Capital);
    pDC->TextOut(10, 40, Fifth);
}
```

## 9.5.2 字符插入

如前所述，**CString** 值实际上是一个字符数组。这允许你定位字符串中的位置并更改其字符。为此，可以使用 `SetAt()` 方法。其语法是：

```
void SetAt(int nIndex, TCHAR ch);
```

以下是一个示例：

```
#include <afxwin.h>
#include <iostream>
using namespace std;

int main()
{
    CString Object("Wall");

    cout << "Object: " << (LPCTSTR)Object << endl;
    Object.SetAt(1, 'o');
    cout << "Name: " << (LPCTSTR)Object << endl;

    return 0;
}
```

## 9.5.3 查找字符

扫描字符串包括访问或检查其每个字符。这样做的原因之一是查找可能是字符串一部分的特定字符。

要扫描字符串中的字符，可以调用 **CString::Find()** 方法。它的重载如下：

```
int Find(TCHAR ch) const;
int Find(TCHAR ch, int nStart) const;
```

要在字符串中查找单个字符，请将字符值或变量作为参数传递。在这种情况下，字符串将从最左侧字符向右进行检查。如果要让扫描从某个位置开始而不是从最左侧字符开始，除了要查找的字符外，请将第二个参数作为 `nStart` 传递。如果在字符串中找到该字符，此方法将返回其首次出现的位置。如果要获取字符的最后一次出现，请改为调用 **ReverseFind()**。其语法是：

```
int ReverseFind(TCHAR ch) const;
```

**Find()** 方法的这两个版本用于查找字符串中的特定字符。或者，你可以指定一组字符，并尝试在字符串中找到其中至少一个。此操作使用 **FindOneOf()** 方法执行。其语法是：

```
int FindOneOf(LPCTSTR lpszCharSet) const;
```

*lpszCharSet* 参数作为字符串传递，该字符串是任意顺序的一组字符。如果编译器在字符串中找到 *lpszCharSet* 参数的任何字符，它将返回其位置。如果 *lpszCharSet* 的任何字符都不在字符串中，此方法将返回 –1。

## 9.5.4 字符标识

每当用户在基于文本的控件中键入字符时，这被称为按键。在执行数据输入时，即使用户同时按下两个键（以输入大写字母或键入特殊字符），一次也只输入一个字符。你可以使用适当的函数来查找用户在应用程序中输入了什么字符。有些函数用于对键盘上的字符类型进行分类。用于这些验证的函数如下：

| 函数 | 含义 |
| :--- | :--- |
| int isalpha(int c); | 如果 c 是字母字符，则返回 true。否则，返回 false |
| int islower(int c); | 如果 c 是小写字母字符，则返回 true。否则，返回 false。 |
| int isupper(int c); | 如果 c 是大写字母字符，则返回 true。否则，返回 false |
| int isdigit(int c); | 如果 c 是数字，则返回 true。否则，返回 false |
| int isxdigit(int c); | 如果 c 是十六进制数字，则返回 true。c 必须是以下字符之一：0、1、2、3、4、5、6、7、8、9、a、b、c、d、e、f、A、B、C、D、E 或 F。否则，返回 false。 |
| int isalnum(int c); | 如果 c 在 0 到 9 之间，或 c 在 a 到 z 之间，或 c 在 A 到 Z 之间，则返回 true。否则，返回 false。 |
| int isascii(int c); | 如果 c 是 ASCII 字符，则返回 true。否则，返回 false |
| int ispunct(int c); | 如果 c 是标点字符，则返回 true。否则，返回 false。 |
| int isprint(int c); | 如果 c 是可打印字符，则返回 true。否则，返回 false。 |
| int isgraph(int c); | 如果 c 是可打印字符且不是空格，则返回 true。 |
| int isspace(int c); | 如果 c 是空格，则返回 true |

## 9.5.5 删除字符

除了 **CString::SetAt()** 方法之外，你还可以使用 **Replace()** 方法将字符串中的一个字符替换为另一个字符。**Replace()** 方法的语法是：

```
int Replace(TCHAR chOld, TCHAR chNew);
```

**Replace()** 方法替换 *chOld* 参数的每个出现。每当找到它时，它就会用 *chNew* 字符替换它。

## 9.6 子字符串

### 9.6.1 简介

子字符串是另一个字符串的一部分的字符或一组字符。因此，要创建字符串，必须首先有一个字符串作为基础。

在声明和初始化 **CString** 变量时，虽然你可以提供尽可能多的字符，但你可能希望变量实际只保留字符串值的一部分。基于此，在声明 CString 变量时创建子字符串，可以使用以下构造函数：

```
CString(LPCTSTR lpsz, int nLength);
```

使用此构造函数时，请将整个字符串作为以 null 结尾的 lpsz 字符串提供。要指定子字符串变量的字符数，请为 nLength 参数提供一个整数值。以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString CorVF = "Commonwealth of Virginia";
    CString Sub(CorVF, 12);

    pDC->TextOut(10, 20, Sub);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_265_0.png)

从这个构造函数你可能会意识到，它的子字符串是从字符串的左侧构建并向右开始计数字符的。一旦达到 nLength 个字符数，它就会创建新字符串并忽略 nLength 之后的字符。

如果字符串已经初始化，并且你想要创建由其左侧一些字符组成的子字符串，可以调用 **CString::Left()** 方法。其语法是：

```
CString Left(int nCount) const;
```

此方法从左侧开始计数字符到 nCount 个字符，并返回由这 nCount 个字符组成的新字符串。以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
```

