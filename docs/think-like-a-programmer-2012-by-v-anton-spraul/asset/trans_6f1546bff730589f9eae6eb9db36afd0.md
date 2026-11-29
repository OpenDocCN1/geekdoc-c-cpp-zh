

been in fourDigitNumber？假设原始输入是 1234。读取前三个数字后，threeDigitNumber 中的值将是 123；fourDigitNumber 中的值将是 1230。一般来说，由于 fourDigitNumber 的乘数是 threeDigitNumber 的 10 倍，前者始终是后者的 10 倍。因此，只需要一个整数变量，因为如果有必要，另一个变量只需乘以 10 即可：

```cpp
cout << "Enter a three-digit or four-digit number: ";
char digitChar = cin.get();
int number = (digitChar - '0') * 100;
digitChar = cin.get();
number += (digitChar - '0') * 10;
digitChar = cin.get();
number += (digitChar - '0');
digitChar = cin.get();
if (digitChar == 10) {
    cout << "Number entered: " << number << "\n";
} else {
    number = number * 10 + (digitChar - '0');
    cout << "Number entered: " << number << "\n";
}
```

现在我们有了一个可利用的模式。考虑将此代码扩展以处理五位数字。在计算出前四位数字的正确值后，我们将重复读取第四个字符时遵循的相同过程，而不是立即显示结果：读取第五个字符，检查它是否是换行符，如果是，则显示之前计算的数字——否则，乘以 10，并加上当前字符的数字值：

```cpp
cout << "Enter a number with three, four, or five digits: ";
char digitChar = cin.get();
int number = (digitChar - '0') * 100;
digitChar = cin.get();
number += (digitChar - '0') * 10;
digitChar = cin.get();
number += (digitChar - '0');
digitChar = cin.get();
if (digitChar == 10) {
    cout << "Number entered: " << number << "\n";
} else {
    number = number * 10 + (digitChar - '0');
    if (digitChar == 10) {
        cout << "Number entered: " << number << "\n";
    } else {
        number = number * 10 + (digitChar - '0');
        cout << "Number entered: " << number << "\n";
    }
}
```

此时，我们可以轻松地将代码扩展以处理六位数字或位数更少的数字。模式很明确：如果下一个字符是另一个数字，则在加上字符的整数数字值之前，先将运行总数乘以 10。基于此理解，我们可以编写一个循环来处理任意长度的数字：

```cpp
cout << "Enter a number with as many digits as you like: ";
char digitChar = cin.get();
int number = (digitChar - '0');
digitChar = cin.get();
while (digitChar != '\n') {
    number = number * 10 + (digitChar - '0');
    digitChar = cin.get();
}
cout << "Number entered: " << number << "\n";
```

在这里，我们读取第一个字符 ①，并确定其数字值 ② 然后我们读取第二个字符 ③ 并到达循环，在循环中检查最近读取的字符是否是换行符 ④。如果不是，我们将循环中的运行总数乘以 10，并在读取下一个字符 ⑥ 之前加上当前字符的数字值 ⑤。一旦到达换行符，运行总数变量 number 包含了要输出的整数值 ⑦。

这处理了一系列字符到其整数等效值的转换。在最终程序中，我们将读取一系列由逗号分隔的数字。每个数字都需要单独读取和处理。一如既往，最好先考虑一个能说明问题的简单情况。让我们考虑输入 101,22[EOL]，其中 [EOL] 明确标记换行符以便清晰。只需修改循环的测试条件，以检查换行符或逗号即可。然后，我们需要将处理一个数字的所有代码放入一个更大的循环中，该循环持续到所有数字都被读取为止。因此，内层循环应在 [EOL] 或逗号时停止，但外层循环应仅在 [EOL] 时停止：

```cpp
char digitChar;
do {
    digitChar = cin.get();
    int number = (digitChar - '0');
    digitChar = cin.get();
    while ((digitChar != '\n') && (digitChar != ',')) {
        number = number * 10 + (digitChar - '0');
        digitChar = cin.get();
    }
    cout << "Number entered: " << number << "\n";
} while (digitChar != '\n');
```

这是小步快跑重要性的另一个绝佳示例。虽然这是一个简短的程序，但如果我们试图从头开始编写，双重循环的套娃特性会导致棘手的代码。不过，当我们通过从前一个程序迈出一步来到达此代码时，它就很简单了。digitChar 的声明 ① 被移到单独一行，以便声明在整个代码中都在作用域内。其余代码与前一个清单相同，只是将其放入一个 do-while 循环中，该循环持续到我们到达换行符 ②。

在解决方案的这部分到位后，我们可以专注于处理单个数字。我们列表中的下一项是将数字 1–26 转换为字母 A–Z。仔细想想，这实际上是我们用来将单个数字字符转换为其整数等效值的过程的逆转。如果我们减去字符 '0' 的编码，以将 0–9 字符编码范围转换为 0–9 整数范围，那么我们应该能够添加一个字符编码，以将 1–26 转换为 A–Z。如果我们添加 'A' 呢？下面是一个尝试，附带示例输入和输出：

```cpp
cout << "Enter a number 1-26: ";
int number;
cin >> number;
char outputCharacter;
outputCharacter = ① number + 'A';
cout << "Equivalent symbol: " << outputCharacter << "\n";

Enter a number 1-26: 5
Equivalent letter: F
```

这不太对。字母表中的第五个字母是 E，而不是 F。问题出在我们正在添加一个从 1 开始的范围内的数字。当我们进行相反方向的转换时，即从字符数字到其整数等效值，我们处理的是从 0 开始的范围。我们可以通过将计算 ① 从 number + 'A' 更改为 number + 'A' - 1 来修复此问题。请注意，我们可以查找字母 A 的字符编码值（在 ASCII 中为 65），然后简单地使用比该值小 1 的值（例如，在 ASCII 中为 number + 64）。不过，我更喜欢第一个版本，因为它更具可读性。换句话说，如果你稍后回来查看此代码，你会更快地记住 number + 'A' - 1 的作用，而不是 number + 64 的作用，因为前者中 'A' 的出现会提醒你正在转换为大写字母。

解决这个问题后，我们可以轻松地将此想法调整为转换为小写字母，方法是将计算 ② 更改为 number + 'a' - 1。标点符号表转换不够简洁，因为表中的标点符号在 ASCII 或任何其他字符编码系统中都不按该顺序出现。因此，我们将不得不通过暴力法来处理此问题：

```cpp
cout << "Enter a number 1-8: ";
int number;
cin >> number;
char outputCharacter;
switch (number) {
① case 1: outputCharacter = '!'; break;
case 2: outputCharacter = '?'; break;
case 3: outputCharacter = ','; break;
case 4: outputCharacter = '!'; break;
case 5: outputCharacter = '\''; break;
case 6: outputCharacter = '('; break;
case 7: outputCharacter = ')'; break;
case 8: outputCharacter = '0' ^ '\\'; break;
}
cout << " Equivalent symbol: " << outputCharacter << "\n";
```

在这里，我们使用了 switch 语句来输出正确的标点字符。请注意，已使用反斜杠作为“转义”以显示单引号。

在将所有内容组合在一起之前，我们还有最后一个子问题要解决：每当最近的值解码为 0 时，就在模式之间切换。请记住，问题描述要求我们将每个整数值对 27 取模（如果当前处于大写模式或小写模式）或对 9 取模（如果处于标点模式）。当结果为 0 时，我们切换到下一个模式。我们需要一个变量来存储当前模式，并在“读取并处理下一个值”循环中加入逻辑，以便在必要时切换模式。跟踪当前模式的变量可以是一个简单的整数，但使用枚举更具可读性。一个好的经验法则：如果变量仅跟踪状态，并且任何特定值都没有固有含义，那么枚举是个好主意。在这种情况下，我们可以有一个变量 int mode，任意规定值 1 表示大写，2 表示小写，3 表示标点。然而，选择这些值并没有固有的原因。当我们稍后回来查看代码时，我们将不得不重新熟悉该系统才能理解 if (mode == 2) 这样的语句。如果我们使用枚举——如语句 (mode == LOWERCASE)——就没有什么需要我们记住的，因为一切都已明确写出。以下是基于此想法产生的代码，并附带示例交互：

```cpp
enum modeType {UPPERCASE, LOWERCASE, PUNCTUATION};
int number;
modeType mode = UPPERCASE;
cout << "Enter some numbers ending with -1: ";
do {
    cin >> number;
    cout << " Number read: " << number;
    switch (mode) {
    case UPPERCASE:
        number %= 27;
        cout << " Modulo 27: " << number << " .";
        if (number == 0) {
            cout << "Switch to LOWERCASE";
            mode = LOWERCASE;
        }
        break;
    case LOWERCASE:
        number %= 27;
        cout << " Modulo 27: " << number << " .";
        if (number == 0) {
```

