
本示例演示了如何在函数内部获取输入；请记住，你可以在函数内部完成本课程讨论过的所有操作。该函数（`displaySumSmallest()`）仅传递一个整数，指示要从用户处获取多少个值，然后函数计算这些值的总和、平均值和最小值。

还添加了第三个函数（`exampleHeader()`），以表明你可以在程序中定义任意数量的函数。

### FunctionEx5.cpp

```cpp
// Simple Function Example 5

#include <iostream>

void exampleHeader(int exampleNumber) {
    cout << "Sample Function Example "
         << exampleNumber << endl << endl;
} // exampleHeader

void displaySumSmallest ( int numValues ) {
    int count; // local variables
    double sum, value, average, smallest;

    cout << "Please enter " << numValues << " values:" << endl;

    sum = 0.0;
    for (count=1; count <= numValues; count++) {
        cin >> value;

        sum = sum + value;

        // if this is the first value entered, assume it is the smallest
        // (count == 1)
        if (count == 1)
            smallest = value;
        else // otherwise compare it against what we think is the smallest
            if (value < smallest)
                smallest = value;
    }

    average = sum / numValues;
    cout << "The sum is: " << sum << endl
         << "The average is: " << average << endl
         << "The smallest is: " << smallest << endl << endl;
} // displaySumSmallest

int main() {
    exampleHeader(5);

    displaySumSmallest(5);
    displaySumSmallest(3);
    displaySumSmallest(8);

    return 0;
} // main
```

## 从 C 函数返回值

函数能够向调用例程返回一个单一值。当函数设计用于执行产生单一值的计算时，这主要很有用。

在函数内部，你使用 return 命令指定希望返回的值。

```
return command Syntax:

**return value;**

return command Semantics:

"The function immediately returns to the calling function when the return statement is executed."

return can appear many times in a function definition.
```

下面的示例展示了两个简短而强大的返回值函数的定义和用法。

upper() 函数旨在将单个字符参数转换为其大写形式。它只转换小写字母，其他所有字符保持不变。它返回结果字符。

larger() 函数旨在返回传递给它的两个整数值中较大的一个。请注意，一个示例使用该函数来简化查找三个然后四个值中最大值的过程。

```cpp
// Simple Function Example 6

#include <iostream>

int larger (int a, int b) {
    if (a > b)
        return a;
    else
        return b;
} // larger

char upper (char ch) {
    if (ch >= 'a' && ch <= 'z')
        return ch-32;
    else return ch;
} // upper

int main() {
    int x=5, y=10, z=2, bigger;
    char f='f', ch1, ch2;

    cout << "Function Example 6" << endl << endl;

    bigger = larger(x,y);
    cout << "bigger=" << bigger << endl;

    cout << "Larger of 20 and 15: "
         << larger(20,15) << endl;

    bigger = larger(x,larger(y,z));
    cout << "Larger of x, y, z: " << bigger << endl;

    cout << "Larger of 1, 2, 6, and 4: "
         << larger(larger(1,2),larger(6,4))
         << endl << endl;

    ch1 = upper('a');
    ch2 = upper('d');
    cout << "upper: " << ch1 << " "
         << ch2 << " " << upper(f)
         << " " << upper('T') << endl;

    return 0;
} // main
```

本示例演示了如何在其他函数内部引用函数。min3() 函数查找三个指定值中的最小值，但它使用 min() 来辅助，从而简化了计算。

### FunctionEx7.cpp

```cpp
// Function Example 7

#include <iostream>

void displayTitle() {
    cout << "C Function Example 7." << endl << endl;
} // displayTitle

float min (float n1, float n2) {
    if (n1 < n2) return n1;
    else return n2;
} // min

float max (float n1, float n2) {
    if (n1 > n2) return n1;
    else return n2;
} // max

float min3 (float n1, float n2, float n3) {
    return min(min(n1,n2),n3);
} // min3

int main() {
    float a,b,c;

    displayTitle();

    cout << "Enter three numbers: ";
    cin >> a >> b >> c;

    cout << "The larger of a and b is "
         << max(a,b) << endl;

    cout << "The smaller of a and b is "
         << min(a,b) << endl;

    cout << "The smaller of a, b and c is "
         << min3(a,b,c) << endl;

    return 0;
} // main
```

下面的示例演示了几个 *通用* 函数，可用于各种应用。因为它们是作为函数编写的，所以将它们包含在其他程序中并引用它们将非常容易。

**lower()** 函数是我们之前研究过的 **upper()** 函数的对应函数，它返回传入的任何大写字母的小写版本，并保持所有其他字符不变。

**getIntRange()** 函数功能强大，它提示用户输入一个在指定范围内的值，该范围作为传递给函数的两个参数指定。它返回该范围内输入的值。

**getYesNo()** 函数是另一个用户提示函数，但在此情况下，它只希望用户用 Yes 或 No 进行响应，由字母 'Y' 或 'N' 表示。该函数将继续提示用户，直到他/她输入大写或小写的 Y 或 N。

### FunctionEx8.cpp

```cpp
// Function Example 8

#include <iostream>

char lower( char ch ) {
 if ( ch >= 'A' && ch <= 'Z') return ch+32;
 else return ch;
} // lower

int getIntRange( int minValue, int maxValue ) {
 int numEntered, error=1;

 do {
 cout << "Enter an integer in the range "
 << minValue << " to " << maxValue << ": ";

 cin >> numEntered;

 if (numEntered < minValue || numEntered > maxValue)
    cout << "Number out of range. Try again." << endl;
 else error = 0;
 } while (error == 1);
 return numEntered;
} // getIntRange

char getYesNo (void) {
char response;
do {
cout << "Enter Y(es or N)o: ";
cin >> response;
response = lower(response);
} while (response != 'y' && response != 'n');
return response;
} // getYesNo

int main() {
char answer;
int num;
cout << "Function Example 8" << endl << endl;
num = getIntRange (10,20);
cout << "User entered " << num << endl << endl;
cout << "This time, user entered "
<< getIntRange (100,250)
<< endl << endl;
answer = getYesNo();
cout << "User answered " << answer << endl;
return 0;
} // main
```

## NFL 四分卫评分公式

近年来，NFL 评论员经常谈论四分卫评分，并引用一个公式来计算四分卫的评分。以下是 NFL 用来计算其四分卫评分的官方公式：

```
a = (((Comp/Att) * 100) - 30) / 20
b = ((TDs/Att) * 100) / 5
c = (9.5 - ((Int/Att) * 100)) / 4
d = ((Yards/Att) - 3) / 4
```

a、b、c 和 d 不得大于 2.375 或小于零。

```
QB Rating = (a + b + c + d) / .06
```

下面的示例程序对用户提供的一组给定数据值执行此计算。它在一个带有一系列值参数的函数中执行计算，并从函数返回计算结果。

### FunctionEx9.cpp

```cpp
// Function Example 9
// NFL Quarterback Rating Formula

#include <iostream>

float max(float a, float b) {
    if (a > b) return a;
    return b;
    // max
}

float min(float a, float b) {
    if (a < b) return a;
    return b;
    // max
}

float calcQuarterbackRating (float Comp, float Att,
                             float TDs, float Int, float Yards) {
    float a,b,c,d;

    a = (((Comp/Att) * 100.0F) -30.0F) / 20.0F;
    b = ((TDs/Att) * 100.0F) / 5.0F;
    c = (9.5F - ((Int/Att) * 100.0F)) / 4.0F;
    d = ((Yards/Att) - 3.0F) / 4.0F;
```
