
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

If you want to specify the number of characters to consider when retrieving the buffer, use the CString::GetBufferSetLength() method. Its syntax is:

```
LPTSTR GetBufferSetLength(int nNewLength);
```

The nNewLength argument specifies the new length of the buffer.

To declare a CString variable that has a single character, use the following constructor:

```
CString(TCHAR ch, int nRepeat = 1);
```

The character can be included between single-quotes. Here is an example:

```
void CExoView::OnDraw(CDC* pDC)
{
       CExerciseDoc* pDoc = GetDocument();
       ASSERT_VALID(pDoc);

       CString Letter('A');

       pDC->TextOut(20, 22, Letter);
}
```

If you want the character to be repeated more than once, you can pass a second argument as nRepeat that holds the number of times that the ch character must be repeated. Here is an example:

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

## 9.5 Working with Individual Characters

### 9.5.1 Character Indexing

The characters or symbols that compose a CString variable are stored in an array of characters. To get the character or symbol at a specific position, you can use the square brackets, the same way you would proceed for an array. This is possible because the square bracket operator is loaded for the CString class:

```
TCHAR operator []( int nIndex ) const;
```

Like an array, the characters of a CString value are stored in a 0-based index, meaning the first character is at index 0, the second at 1, etc. Imagine you have a string declared and initialized as:

```
CString Capital("Antananarivo");
```

To get the 5th character of this string, you could write:

```
CString Fifth = Capital[4];
```

Here is an example:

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

Besides the square brackets, to access the character stored at a certain position in a string, you can call the GetAt(). Its syntax is:

```
TCHAR GetAt( int nIndex ) const;
```

Here is an example of using it:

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

## 9.5.2 Character Insertion

As stated already, a **CString** value is in fact an array of characters. This allows you to locate a position in the string and change its character. To do this, you can use the `SetAt()` method. Its syntax is:

```
void SetAt(int nIndex, TCHAR ch);
```

Here is an example:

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

## 9.5.3 Finding a Character

Scanning a string consists of visiting or examining each one of its characters. One of the reasons you would do this is to look for a particular character that may be part of the string.

To scan a string for a character, you can call the **CString::Find()** method. It is overloaded as follows:

```
int Find(TCHAR ch) const;
int Find(TCHAR ch, int nStart) const;
```

To look for a single character in the string, pass a character value or variable as argument. In this case, the string would be examined from the most left character to the right. If you want the scanning to start at a certain position instead of from the most left character, besides the character to look for, pass a second argument as `nStart`. If the character is found in the string, this method returns the position of its first occurrence. If you want to get the last occurrence of the character, call the **ReverseFind()** instead. Its syntax is:

```
int ReverseFind(TCHAR ch) const;
```

These two versions of the **Find()** method are used to find a particular character in a string. Alternatively, you can specify a group of characters and try to find, at least, any one of them in the string. This operation is performed using the **FindOneOf()** method. Its syntax is:

```
int FindOneOf(LPCTSTR lpszCharSet) const;
```

The *lpszCharSet* argument is passed as a string which is a group of characters in any order. If the compiler finds any character of the *lpszCharSet* argument in the string, it returns its position. If none of the *lpszCharSet* characters is in the string, this method returns –1.

## 9.5.4 Character Identification

Every time the user types a character in a text-based control, this is referred to as a keystroke. When performing data entry, even if the user presses two keys simultaneously (to enter an uppercase letter or to type a special character), only one character is entered at a time. You can find out what character the user had entered in your application using appropriate functions. Some functions are used to categorize the types of characters on the keyboard. The functions used for these validations are as follows:

| Function | Meaning |
| :--- | :--- |
| int isalpha(int c); | Returns true if c is an alphabetic character. Otherwise, returns false |
| int islower(int c); | Returns true if c is an alphabetic character in lowercase. Otherwise, returns false. |
| int isupper(int c); | Returns true if c is an alphabetic character in uppercase. Otherwise, returns false |
| int isdigit(int c); | Returns true if c is a digit. Otherwise, returns false |
| int isxdigit(int c); | Returns true if c is a hexadecimal digit. c must be one of the following 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, f, A, B, C, D, E, or F. Otherwise, returns false. |
| int isalnum(int c); | Returns true if c is between 0 and 9 or if c is between a and z or if c is between A and Z. Otherwise, returns false. |
| int isascii(int c); | Returns true if c is an ASCII character. Otherwise, returns false |
| int ispunct(int c); | Returns true if c is a punctuation character. Otherwise, returns false. |
| int isprint(int c); | Returns true if c is a printable character. Otherwise, returns false. |
| int isgraph(int c); | Returns true if c is a printable character and is not an empty space. |
| int isspace(int c); | Returns true if c is an empty space |

## 9.5.5 Removing Characters

Besides the **CString::SetAt()** method, you can also use the **Replace()** method to replace a character of the string with another character. The syntax of the **Replace()** method is:

```
int Replace(TCHAR chOld, TCHAR chNew);
```

The **Replace()** method replaces each occurrence of the *chOld* argument. Whenever it finds it, it replaces it with the *chNew* character.

## 9.6 Sub Strings

### 9.6.1 Introduction

A sub string is a character or a group of characters that is part of another string. Therefore, to create a string, you must first have a string as basis.

When declaring and initializing a **CString** variable, although you can provide as many characters as possible, you may want the variable to actually hold only part of the string value. Based on this, to create a sub string when declaring a CString variable, you can use the following constructor:

```
CString(LPCTSTR lpsz, int nLength);
```

When using this constructor, provide the whole string as the null-terminated lpsz string. To specify the number of characters for the sub string variable, provide an integer value for the nLength argument. Here is an example:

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

As you may realize from this constructor, its sub string is built from the left side of the string and starts counting characters towards the right. Once it reaches the nLength number of characters, it creates the new string and ignores the characters beyond nLength.

If the string has already been initialized and you want to create a sub string made of some characters from its left side, you can call the **CString::Left()** method. Its syntax is:

```
CString Left(int nCount) const;
```

This method starts counting characters from the left to nCount characters and returns a new string made of those nCount characters. Here is an example:

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
```
