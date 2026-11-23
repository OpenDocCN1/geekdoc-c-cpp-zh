

这是一个示例：

```
//To test default argument behavior
//Uses iostream
void default_args(int arg1, int arg2, int arg3 = -3,
int arg4 = -4)
{
cout << arg1 << ' ' << arg2 << ' ' << arg3 << ' ' << arg4
<< endl;
}
```

对其的调用可以使用两个、三个或四个参数。例如，调用

```
default_args(5, 6);
```

提供非默认参数并使用两个默认参数。输出为

5 6 -3 -4

接下来，考虑

```
default_args(6, 7, 8);
```

此调用提供非默认参数和第一个默认参数，最后一个参数使用默认值。此调用给出以下输出：

6 7 8 -4

调用

```
default_args(5, 6, 7, 8);
```

从参数列表中分配所有参数并给出以下输出：

5 6 7 8

## 自测练习

- 22. 假设 c 是 char 类型的变量。以下两条语句有什么区别？

```
cin >> c;
```

和

```
cin.get(c);
```

- 23. 假设 c 是 char 类型的变量。以下两条语句有什么区别？
cout << c;
和
cout.put(c);

- 24. （此问题适用于阅读过可选章节“putback 成员函数”的读者。）putback 成员函数将一个符号“放回”输入流。放回的符号必须是从流中输入的最后一个符号吗？例如，如果你的程序从输入流中读取一个 ‘a’，它可以使用 putback 函数放回一个 ‘b’ 吗，还是只能放回一个 ‘a’？

- 25. 考虑以下代码（并假设它被嵌入到一个完整且正确的程序中并运行）：

```
char c1, c2, c3, c4;
cout << "Enter a line of input:\n";
cin.get(c1);
cin.get(c2);
cin.get(c3);
cin.get(c4);
cout << c1 << c2 << c3 << c4 << "END OF OUTPUT";
```

如果对话如下开始，下一行输出将是什么？

![](img/c90b04008604404dac5baf37159858ca_381_0.png)

- 26. 考虑以下代码（并假设它被嵌入到一个完整且正确的程序中并运行）：

```
char next;
int count = 0;
cout << "Enter a line of input:\n";
cin.get(next);
while (next != '\n')
{
    if ((count % 2) == 0)
        cout << next;
    count++;
    cin.get(next);
}
```

如果对话如下开始，下一行输出将是什么？

![](img/c90b04008604404dac5baf37159858ca_381_1.png)

- 27. 假设运行自测练习 26 中描述的程序，且对话如下开始（而不是如自测练习 26 中所示开始）。下一行输出将是什么？

```
Enter a line of input:
0 1 2 3 4 5 6 7 8 9 10 11
```

- 28. 考虑以下代码（并假设它被嵌入到一个完整且正确的程序中并运行）：

```
char next;
int count = 0;
cout << "Enter a line of input:\n";
cin >> next;
while (next != '\n')
{
    if ((count % 2) == 0)
        cout << next;
    count++;
    cin >> next;
}
```

如果对话如下开始，下一行输出将是什么？

```
Enter a line of input:
0 1 2 3 4 5 6 7 8 9 10 11
```

- 29. 定义一个名为 copy_char 的函数，它接受一个输入流作为参数。调用时，copy_char 将从作为其参数给出的输入流中读取一个字符，并将该字符写入屏幕。你应能使用 cin 或输入文件流作为 copy_char 函数的参数来调用你的函数。（如果参数是输入文件流，则在调用函数之前流已连接到文件，因此 copy_char 不会打开或关闭任何文件。）例如，以下两次对 copy_char 的调用中，第一次将从文件 stuff.dat 向屏幕复制一个字符，第二次将从键盘向屏幕复制一个字符：

```
ifstream fin;
fin.open("stuff.dat");
copy_char(fin);
copy_char(cin);
```

- 30. 定义一个名为 copy_line 的函数，它接受一个输入流作为参数。调用时，copy_line 从作为其参数给出的输入流中读取一行输入，并将该行写入屏幕。你应能使用 cin 或输入文件流作为 copy_line 函数的参数来调用你的函数。（如果参数是输入文件流，则在调用函数之前流已连接到文件，因此 copy_line 不会打开或关闭任何文件。）例如，以下两次对 copy_line 的调用中，第一次将从文件 stuff.dat 向屏幕复制一行，第二次将从键盘向屏幕复制一行：

```
ifstream fin;
fin.open("stuff.dat");
copy_line(fin);
copy_line(cin);
```

- 31. 定义一个名为 send_line 的函数，它接受一个输出流作为参数。调用时，send_line 从键盘读取一行输入，并将该行输出到作为其参数给出的输出流。你应能使用 cout 或输出文件流作为其参数来调用你的函数。（如果参数是输出文件流，则在调用函数之前流已连接到文件，因此 send_line 不会打开或关闭任何文件。）例如，以下对 send_line 的调用中，第一次将从键盘向文件 morestuff.dat 复制一行，第二次将从键盘向屏幕复制一行：

```
ofstream fout;
fout.open("morestuff.dat");
cout << "Enter 2 Lines of input:\n";
send_line(fout);
send_line(cout);
```

- 32. （此练习适用于学习过默认参数可选章节的读者。）以下函数对以下调用会提供什么输出？

```
void func(double x, double y = 1.1, double z = 2.3)
{
    cout << x << " " << y << " " << z << endl;
}
```

调用：

  - a. func(2.0);
  - b. func(2.0, 3.0);
  - c. func(2.0, 3.0, 4.0);

- 33. （此练习适用于学习过默认参数可选章节的读者。）编写几个重载函数名的函数，以实现与上一自测练习中默认函数参数的所有调用相同的效果。

## eof 成员函数

每个输入文件流都有一个名为 eof 的成员函数，可用于确定何时已读取完整个文件且程序没有更多输入可读。这是我们介绍的确定程序何时读取完文件中所有内容的第二种技术。

字母 eof 代表 end of file，eof 通常通过发音三个字母 e-o-f 来读出。函数 eof 不接受参数，因此如果输入流名为 fin，则对函数 eof 的调用写作

```
fin.eof()
```

这是一个布尔表达式，可用于控制 while 循环、do-while 循环或 if-else 语句。如果程序已读取超过输入文件的末尾，则该表达式满足（即为真）；否则，上述表达式不满足（即为假）。

由于我们通常想要测试是否未到达文件末尾，因此对成员函数 eof 的调用通常与 not 一起使用。回顾在 C++ 中，符号 ! 用于表示 not。例如，考虑以下语句：

```
if ( ! fin.eof() )
    cout << "Not done yet.";
else
    cout << "End of the file.";
```

if 后面的布尔表达式的意思是“未到达与 fin 连接的文件的末尾”。因此，上述 if-else 语句将向屏幕输出以下内容：

Not done yet.

前提是程序尚未读取超过与流 fin 连接的文件的末尾。如果程序已读取超过文件末尾，则 if-else 语句将输出以下内容：

End of the file.

使用 eof 成员函数的另一个示例是，假设输入流 in_stream 已通过调用 open 连接到一个输入文件。那么可以使用以下 while 循环将文件的全部内容写入屏幕：

```
in_stream.get(next);
while ( ! in_stream.eof() )
{
    cout << next;
    in_stream.get(next);
}
```

这个 while 循环使用成员函数 get() 将输入文件中的每个字符读入 char 变量 next，然后将该字符写入屏幕。程序超过文件末尾后，in_stream.eof() 的值将从 false 变为 true。因此，

```
(! in_stream.eof())
```

将从 true 变为 false，循环结束。

请注意，in_stream.eof() 直到程序尝试读取文件末尾之后的一个字符时才会变为 true。例如，假设文件包含以下内容（c 之后没有换行符）：

```
ab
c
```

这实际上是以下四个字符的列表：

```
ab<the new-line character '\n'>c
```

该循环读取一个 'a' 并将其写入屏幕，然后读取一个 'b' 并将其写入屏幕，接着读取换行符 '\n' 并将其写入屏幕，然后读取一个 'c' 并将其写入屏幕。此时，循环已读取文件中的所有字符。但是，in_stream.eof() 仍将为 false。in_stream.eof() 的值直到程序尝试再读取一个字符时才会从 false 变为 true。这就是为什么 while 循环以 in_stream.get(next) 结束。循环需要读取一个额外字符才能结束循环。

文件末尾有一个特殊的文件结束标记。成员函数 eof 直到读取此文件结束标记时才会从 false 变为 true。这就是为什么示例 while 循环可以读取超出你认为的文件最后一个字符的一个字符。但是，此文件结束标记不是普通字符，不应像普通字符一样操作。你可以读取此文件结束标记，但不应再次将其写出。如果你写出文件结束标记，结果是不可预测的。系统会自动在每个文件末尾为你放置此文件结束标记。

下一个编程示例使用 eof 成员函数来确定程序何时已读取完整个输入文件。

你现在有两种检测文件末尾的方法。你可以使用 eof 成员函数，也可以使用我们在编程提示“检查文件末尾”中描述的方法。在大多数情况下，你可以使用任一方法，许多程序员在不同情况下使用不同的方法。如果你没有其他理由偏好这两种方法中的一种，则请使用以下一般规则：当你将输入视为文本并使用 get 成员函数读取输入时，使用 eof 成员函数；当你处理数值数据时，使用另一种方法。

决定如何测试输入文件的末尾

