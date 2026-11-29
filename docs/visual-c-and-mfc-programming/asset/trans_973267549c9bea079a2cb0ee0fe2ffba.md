

如果字符是大写字母，它将被转换为小写。如果字符已经是小写，它将保持小写。数字和其他字符保持“原样”。

## 9.8 String Comparisons

### 9.8.1 Case Sensitivity

字符串比较包括找出两个字符串的值是否相同。要执行此类比较，**CString** 类提供 **Collate()** 方法。其语法是：

```
int Collate(LPCTSTR lpsz) const;
```

调用此方法的字符串将与 _lpsz_ 参数逐字符进行比较，并考虑每个字符组合的大小写。要执行比较，此方法参考用户计算机控制面板中的区域设置，涉及所使用的数字、日期、时间和货币系统。

对于大多数拉丁语言（包括美国英语），比较从左字符开始：

- 如果字符串（调用此方法的字符串）第一个位置（[0]）的字符与另一字符串（_lpsz_ 参数）位置 [0] 处的第一个字符具有相同的 ANSI 值，则该方法跳过此位置，并继续与下一个字符位置进行比较。如果两个字符串对应位置的所有字符在 ANSI 映射上完全相同，则此方法返回 0，表示字符串相等。

- 如果某位置 x 处的字符的 ANSI 值高于另一字符串同一位置 x 处对应字符的 ANSI 值，则该方法返回正值并停止比较。

- 如果某位置 x 处的字符的 ANSI 值低于另一字符串同一位置 x 处对应字符的 ANSI 值，则该方法返回负值并停止比较。

以下是示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString CS = "Charles Stanley";
    CString AS = "charles stanley";

    int Result = CS.Collate(AS);

    if( Result > 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Higher than charles Stanley");
    else if( Result == 0 )
        pDC->TextOut(10, 20, "Charles Stanley and charles Stanley are equal");
    else // if( Result < 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Lower than charles Stanley");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_272_0.png)

除了 Collate() 方法外，CString 类还提供 Compare() 方法来执行两个字符串字符的区分大小写比较。其语法是：

```
int Compare(LPCTSTR lpsz) const;
```

此方法将位置 x 处的字符与另一 lpsz 字符串同一位置 x 处的字符进行比较。执行比较所用的方法相同，区别在于 Compare() 方法不参考用户的区域设置。

### 9.8.2 Case Insensitivity

如上所述，Collate() 方法在比较过程中考虑字符的大小写，并参考用户的区域设置。如果您只想进行简单的比较以查找两个字符串是否相同，而不考虑其字符的大小写，可以调用 CString::CollateNoCase() 方法。其语法是：

```
int CollateNoCase(LPCTSTR lpsz) const;
```

此成员函数认为字母表由单一大小写的字符组成，意味着字符 a 与字符 A 完全相同。其他符号和数字被视为“原样”。其执行过程如下：

- 一个字符串在位置 x 处的字符与另一字符串同一位置处的对应字符进行比较。如果两个字符相同，则比较继续进行下一个字符。如果两个字符串在相同位置的所有字符都相同且字符串长度相同，则此方法返回 0，表示字符串相同：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString CS = "Charles Stanley";
    CString AS = "charles Stanley";

    int Result = CS.CollateNoCase(AS);

    if( Result > 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Higher than charles Stanley");
    else if( Result == 0 )
        pDC->TextOut(10, 20, "Charles Stanley and charles Stanley are equal");
    else // if( Result < 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Lower than charles Stanley");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_273_0.png)

- 如果某位置 x 处的字符的有序值高于另一字符串同一位置 x 处对应字符的有序值，则该方法返回正值并停止比较。

- 如果某位置 x 处的字符的有序值低于另一字符串同一位置 x 处对应字符的有序值，则该方法返回负值并停止比较。

以下是示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString YS = "Jeremie Stanley";
    CString IS = "Jeremie Andy";

    int Result = YS.CollateNoCase(IS);

    if( Result > 0 )
        pDC->TextOut(10, 20, "Jeremy Stanley is Higher than Jeremie Stanley");
    else if( Result == 0 )
        pDC->TextOut(10, 20, "Jeremy Stanley and Jeremie Stanley are equal");
    else // If( Result < 0 )
        pDC->TextOut(10, 20, "Jeremy Stanley is Lower than Jeremie Stanley");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_273_1.png)

或者，要对 CString 变量执行不区分大小写的字符串比较，可以使用 CompareNoCase() 方法。其语法是：

```
int CompareNoCase(LPCTSTR lpsz) const;
```

CompareNoCase() 方法在执行比较时不参考用户的区域设置。

除了 CollateNoCase() 和 CompareNoCase() 方法外，CString 类还提供了一种更简单、可能更熟悉的执行值比较的方式。可以对 CString 变量使用布尔运算符 ==、!=、<、<=、>、>= 执行不区分大小写的比较。这些运算符可以应用于两个 CString 变量，或 **CString** 与空终止字符串变量的组合。运算符重载如下：

```
BOOL operator ==( const CString& s1, const CString& s2 );
BOOL operator ==( const CString& s1, LPCTSTR s2 );
BOOL operator ==( LPCTSTR s1, const CString& s2 );
BOOL operator !=( const CString& s1, const CString& s2 );
BOOL operator !=( const CString& s1, LPCTSTR s2 );
BOOL operator !=( LPCTSTR s1, const CString& s2 );
BOOL operator <( const CString& s1, const CString& s2 );
BOOL operator <( const CString& s1, LPCTSTR s2 );
BOOL operator <( LPCTSTR s1, const CString& s2 );
BOOL operator >( const CString& s1, const CString& s2 );
BOOL operator >( const CString& s1, LPCTSTR s2 );
BOOL operator >( LPCTSTR s1, const CString& s2 );
BOOL operator <=( const CString& s1, const CString& s2 );
BOOL operator <=( const CString& s1, LPCTSTR s2 );
BOOL operator <=( LPCTSTR s1, const CString& s2 );
BOOL operator >=( const CString& s1, const CString& s2 );
BOOL operator >=( const CString& s1, LPCTSTR s2 );
BOOL operator >=( LPCTSTR s1, const CString& s2 );
```

这些运算符的工作方式与您处理条件语句时习惯的方式完全相同，只是操作数必须是字符串值。

## Chapter 10: Characteristics of a Window's Frame

- 窗口框架概述
- 窗口创建

## 10.1 Introduction to Win32 Library

### 10.1.1 Overview

Win32 是一个由数据类型、变量、常量、函数和类（主要是结构）组成的库，可用于为 Microsoft Windows 操作系统创建应用程序。典型应用程序由至少两个对象组成：一个控件和承载控件的宿主对象。

要使用 Microsoft Visual C++ 创建 Win32 应用程序，请显示“新建”（5 和 6 版本）或“新建项目”（7 版本）对话框，并选择 Win32 应用程序（5 和 6）或 Win32 项目（7）项。

就像 C++ 程序始终有 main() 函数一样，Win32 程序使用一个名为 WinMain 的中心函数。该函数的语法是：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow );
```

与 C++ main() 函数不同，WinMain() 函数的参数不是可选的。您的程序需要它们来与操作系统通信。

要使用 Microsoft Foundation Class (MFC) 库创建应用程序，我们已了解可以创建从 CWinApp 派生的类。CWinApp 类实现 WinMain() 函数的角色。为了提供尽可能完整的功能，该类配备了适当的变量和方法。

### Practical Learning: Exploring the Win32 Library

- 1. 启动 Microsoft Visual C++ 或 Visual Studio，并显示“新建”对话框及其“项目”属性页（MSVC 6）或“新建项目”对话框（MSVC 7）
- 2. 将项目类型设置为 Win32 应用程序或 Win32 项目
- 3. 将名称设置为 Win32B 并单击“确定”
- 4. 将项目设置为 Windows 应用程序的空项目，并单击“完成”
- 5. 创建名为 Exercise 的 C++ 源文件
- 6. 在空文件中，键入：
```
#include <windows.h>

INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
   return 0;
}
```
- 7. 保存全部

