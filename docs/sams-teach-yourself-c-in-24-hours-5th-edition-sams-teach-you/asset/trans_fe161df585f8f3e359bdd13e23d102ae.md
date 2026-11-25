

```
164: pType = new int[newSize];
165: for (int i = 0; i < newSize; i++)
166: pType[i] = 0;
167: }
168: }
110: int& Array::operator[] ( int offset)
111: {
112: int size = getSize();
113: if (offset >= 0 && offset < size)
114: return pType[offset];
115: throw XBoundary();
116: }
117: }
118: const int& Array::operator[] ( int offset) const
119: {
120: int size = getSize();
121: if (offset >= 0 && offset < size)
122: return pType[offset];
123: throw XBoundary();
124: }
125: }
126: }
127: }
128: int main()
129: {
130: try
131: {
132: int choice;
133: std::cout << "Enter the array size: ";
134: std::cin >> choice;
135: Array intArray(choice);
136: for (int j = 0; j < 100; j++)
137: {
138: intArray[j] = j;
139: std::cout << "intArray[" << j << "] OK..."
140: << "\n";
141: }
142: }
143: catch (XBoundary)
144: {
145: std::cout << "Unable to process your input\n";
146: }
147: catch (XSize exception)
148: {
149: exception.printError();
150: }
151: catch (...)
152: {
153: std::cout << "Something went wrong."
154: << " but I've no idea what!" << "\n";
155: }
156: std::cout << "Done\n";
157: }
158: }
```

```
Enter the array size: 5
Too small! Received: 5
Done

Enter the array size: 50000
Too big! Received: 50000
Done

Enter the array size: 12
intArray[0] OK
intArray[1] OK ...
intArray[2] OK ...
intArray[3] OK ...
intArray[4] OK ...
intArray[5] OK ...
intArray[6] OK ...
intArray[7] OK ...
intArray[8] OK ...
intArray[9] OK ...
intArray[10] OK ...
intArray[11] OK
Unable to process your input
Done
```

清单 24.2 在 XSize 类中声明了一个虚函数 printError()，用于显示错误消息和类的实际大小。这在每个派生类中都被重写。

在第 147 行，异常对象被声明为引用。当使用对象的引用调用 printError() 时，多态性会导致调用正确的 printError() 版本。第一次运行时，用户请求大小为 5 的数组。这会导致抛出 XTooSmall 异常；即在第 147 行捕获的 XSize 异常。第二次运行时，用户请求大小为 50,000 的数组，这会导致抛出 XTooBig 异常。这也在第 147 行被捕获，但多态性会导致打印正确的错误字符串。当用户最终请求大小为 12 的数组时，数组会被填充，直到抛出 XBoundary 异常并在第 143 行被捕获。

## 编写专业质量的代码

掌握了模板和异常后，你已经具备了 C++ 中一些更高级特性的能力。在放下本书之前，花点时间讨论一下编写专业质量代码的要点是有价值的。当你超出业余爱好者的范围，作为开发团队的一员工作时，你必须编写不仅能运行而且能被他人理解的代码。你的代码还必须由你（随着客户需求的变化）以及你离开项目后的其他人来维护和支持。

虽然你采用哪种风格并不重要，但采用一致的编码风格很重要。一致的风格使得更容易猜测你代码中某部分的含义，并避免了需要去查询上次调用函数时是否使用了大写字母开头的拼写。

以下指南只是一种做事方式，但它们已通过个人经验得到验证。你也可以轻松地制定自己的指南，但这些能帮助你入门。

虽然拉尔夫·沃尔多·爱默生说过，“愚蠢的一致是小心灵的妖魔”，但爱默生从未需要在截止日期前交付一个 100,000 行的 C++ Web 应用程序。在代码中保持一定的一致性是件好事。如果你遵循团队的风格，这会让你和你的同事的生活更轻松。这并不意味着风格必须永久固定（改进和新想法层出不穷），但一致性使得每个人更容易协作。

要明白存在许多不同的风格，并且在以下话题上你可能会遇到严重的分歧。请记住，这些是指南，而非绝对准则。

## 大括号

如何对齐大括号可能是 C 和 C++ 程序员之间最具争议的话题。以下是我建议的技巧：

- 匹配的大括号应垂直对齐。
- 定义或声明中最外层的大括号应位于左边距。其中的语句应缩进。所有其他大括号应与其引导语句对齐。
- 对于非常长的代码块，你应该在右大括号后添加注释，标识代码块的目的。当你看着右大括号却不确定左大括号在哪里时，这就是一个“非常长的代码块”。例如：

```
if (condition == true)
{
    // many lines of code including other blocks
    // many lines of code including other blocks
    // many lines of code including other blocks
} // if (condition == true)
```

- 不应有代码与大括号出现在同一行。例如：

```
if (condition == true)
{
    j = k;
    someFunction();
}
m++;
```

## 长行

保持行宽在单屏可显示的范围内。靠右的代码容易被忽略，横向滚动也很烦人。当一行被断开时，缩进随后的行。尝试在合理的位置断行，并尽量将中间运算符留在上一行的末尾（而不是下一行的开头），以便清楚地表明该行并非独立，后面还有内容。

在 C++ 中，函数通常比 C 语言中的短得多，但这个古老而明智的建议仍然适用。尽量保持函数足够短，以便在一页上显示整个函数。

制表符大小应为三个或四个空格。确保你的编辑器将每个制表符转换为该大小。

## switch 语句

按以下方式缩进 switch 语句以节省水平空间：

```
switch(variable)
{
case ValueOne:
    actionOne();
    break;
case ValueTwo:
    actionTwo();
    break;
default:
    // bad action!
    break;
}
```

## 程序文本

你可以遵循以下几条技巧来编写易于阅读的代码。易于阅读的代码也易于维护：

- 使用空白符帮助可读性。
- 对象和数组实际上是指同一事物。不要在对象引用（->, ->[]）中使用空格。
- 一元运算符与其操作数相关联，因此不要在它们之间放置空格。在远离操作数的一侧放置空格。一元运算符包括 !, ~, ++, --, -, *（用于指针）, &（强制转换）, 和 sizeof。
- 二元运算符两侧应有空格：=, +=, -=, *, /, %, >>, <<, <, <=, >, >=, == !=, &, &&, |, ||, ?: , =, +=，等等。
- 不要使用缺少空格来表示优先级（4+ 3*2）。
- 在逗号和分号后放置空格，而不是前面。
- 括号两侧不应有空格。
- 关键字，例如 if，应由空格分隔：if (a == b)。
- 注释正文应与 / 之间用空格分隔。
- 将指针或引用指示符放在类型名旁边，而不是变量名旁边。这样做：

```
char* foo;
int& theInt;
```

而不是这样：

```
char *foo;
int &theInt;
```

- 除非变量相关，否则不要在同一行声明多个变量。

## 标识符名称

以下是使用标识符的一些指南：

- 标识符名称应足够长，以便具有描述性。
- 避免晦涩的缩写。
- 花时间和精力把东西拼写完整。
- 短名称（i, p, x 等）应仅在其简洁性使代码更易读且用法如此明显以至于不需要描述性名称时使用。
- 变量名称的长度应与其作用域成正比。
- 确保标识符在外观和发音上彼此不同，以最大限度地减少混淆。
- 函数（或方法）名称通常是动词或动词-名词短语：search(), reset(), findParagraph(), showCursor()。变量名称通常是抽象名词，可能带有额外的名词：count, state, windSpeed, windowHeight。布尔变量应适当命名：windowIconized, fileIsOpen。

## 名称的拼写和大小写

在创建自己的风格时，不应忽略拼写和大小写。这些方面的一些技巧包括以下内容：

- 标识符应保持一致——在适当的地方使用混合大小写。函数名、类、typedef、结构体名称、数据成员和局部变量应以小写字母开头（通常称为驼峰命名法，如 myVariable）。
- 枚举常量应以几个小写字母开头作为枚举的缩写。例如：

```
enum TextStyle
{
    tsPlain,
    tsBold,
    tsItalic,
    tsUnderscore,
};
```

## 注释

注释可以大大简化程序的理解。通常，你会在几天甚至几个月内不处理某个程序，而将注意力转向更高优先级的项目。在此期间，你可能会忘记某段代码的作用或为何包含它。当其他人阅读你的代码时，也可能出现理解代码的问题。以一致且经过深思熟虑的风格应用的注释，其价值值得付出努力。关于注释，有几条技巧值得记住：

