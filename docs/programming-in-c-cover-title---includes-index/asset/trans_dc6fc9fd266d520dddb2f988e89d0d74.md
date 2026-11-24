

| 行 | Prog 6-8.c | 输出窗口 |
|------|------------|-----------|
| 1 | //Search set and scanf function | 请输入你的名字 daman |
| 2 | #include<stdio.h> | 你的名字是 da |
| 3 | main() | 备注： |
| 4 | { | • 搜索集区分大小写 |
| 5 | char name[20]; | • 如果指定的搜索集是 [abcd] 且 |
| 6 | printf("Enter your name\n"); | 输入的字符串是 daman，则不会读取任何字符， |
| 7 | scanf("%[abcd]",name); | 因为字符 D 不属于 |
| 8 | printf("Your name is %s",name); | 搜索集 |
| 9 | } | |

程序 6-8 | 一个用于说明搜索集和 scanf 函数用法的程序

- ii. 如果括号中的第一个字符是脑插符（即 ^），则搜索集会反转，以包含除括号内字符之外的所有字符（甚至包括空白字符）。例如，搜索集 '[abcd]' 会在输入中查找除 a、b、c 和 d 之外的任何字符。scanf 函数会读取输入字符，并在遇到字符 a、b、c 或 d 时停止。程序 6-9 中的代码片段说明了这一事实。

| 行 | Prog 6-9.c | 输出窗口 |
|------|------------|-----------|
| 1 | //Inverted search set and scanf function | 请输入你的名字 Neha |
| 2 | #include<stdio.h> | 你的名字是 Neh |
| 3 | main() | 注意： |
| 4 | { | • 只有在遇到括号内指定的任何 |
| 5 | char name[20]; | 字符时，输入才会终止 |
| 6 | printf("Enter your name\n"); | 遇到 |
| 7 | scanf("%[^abcd]",name); | • 匹配过程区分大小写 |
| 8 | printf("Your name is %s",name); | • 重新执行代码并输入姓名 |
| 9 | } | 以大写形式，即 NEHA。即使按下回车键，输入也不会终止。输入字符 'a' 然后按下回车键。输入随后将终止。 |

程序 6-9 | 一个用于说明反向搜索集和 scanf 函数用法的程序

反向搜索集可以与 scanf 函数一起用于读取一行文本。程序 6-10 中的代码片段说明了使用反向搜索集读取一行文本的方法。

| 行 | Prog 6-10.c | 输出窗口 |
|------|-------------|-----------|
| 1 | //Reading a line of text using inverted search set | 输入一行文本： |
| 2 | #include<stdio.h> | 我们可以改变命运！！ |
| 3 | main() | 你输入的文本是： |
| 4 | { | 我们可以改变命运！ |
| 5 | char line[50]; | 备注： |
| 6 | printf("Enter a line of text\n"); | • 可以使用反向搜索集 "^[n]" |
| 7 | scanf("%[^\n]",line); | 读取字符，直到遇到新行 |
| 8 | printf("The text you entered is\n%s",line); | 字符 |
| 9 | } | |

程序 6-10 | 一个用于说明使用反向搜索集读取一行文本的程序

- iii. 搜索集可用于包含特定范围内的字符。例如，搜索集 %[d-f] 会在输入中查找介于 d 到 f 范围内的任何字符，即 d、e 和 f。

- d. scanf 函数会自动使用空字符终止输入字符串，因此字符数组应足够大，以容纳输入字符串加上终止空字符。

- e. 使用 scanf 函数读取字符串时，无需强制使用地址运算符（即取地址符 &）与字符串变量名配合使用。放宽这一要求的原因是，scanf 函数需要一个左值作为参数，用于存储输入。由于字符串变量是字符数组，而数组名指的是数组第一个元素的地址，因此字符串变量名本身即指代该左值。不过，如果与字符串变量名一起使用取地址运算符，也不会出现问题，因为它同样指向同一地址。程序 6-11 中的代码片段说明了这一事实。

| 行 | Prog 6-11.c | 内存内容 | 输出窗口 |
|------|-------------|-----------|-----------|
| 1 | //Usage of address-of operator with string variable is not mandatory | name | 请输入你的名字 Ajay |
| 2 | #include<stdio.h> | A j a y \0 | 你的名字是 Ajay |
| 3 | main() | 4000 4001 4002 4003 4004 | 请再次输入你的名字 Ajay |
| 4 | { | | 你的名字是 Ajay |
| 5 | char name[5]; | | 备注： |
| 6 | printf("Enter your name\n"); | | • 使用 scanf 函数处理字符串变量时，无需强制使用地址运算符 |
| 7 | scanf("%s",name); | | • name 和 &name 都指向同一内存地址，即 4000 |
| 8 | printf("Your name is %s\n",name); | | 请记住： |
| 9 | printf("Enter your name again\n"); | | • name 与 &name 的区别在于 name 的类型为 char*，而 &name 的类型为 char(*)[5] |
| 10 | scanf("%s",&name); | | |
| 11 | printf("Your name is %s\n",name); | | |
| 12 | } | | |
| 13 | | | |

程序 6-11 | 一个用于说明与字符串变量一起使用地址运算符并非强制性的程序

- 2. 使用 getchar 函数：getchar 函数用于从终端（即键盘）读取一个字符。getchar 函数的原型为 int getchar(void)；并位于 stdio.h 头文件中。getchar 函数从键盘读取一个字符并返回所读字符的 ASCII 码。由于字符串是字符序列，可以反复调用 getchar 函数来读取字符串。程序 6-12 中的代码片段说明了使用 getchar 函数读取字符串的方法。

- 3. 使用 gets 函数：在运行时从用户处接受字符串的另一种便捷方法是使用 gets 库函数。gets 函数的原型为 char *gets(char*)；并位于 stdio.h 头文件中。gets 函数接受字符数组或字符指针作为参数，从键盘读取字符直到遇到换行字符，将它们存储在字符数组或字符指针指向的内存位置中，在字符串末尾追加空字符，并返回存储字符串的位置的起始地址。程序 6-13 中的代码片段说明了使用 gets 函数的方法。

| 行 | Prog 6-12.c | 输出窗口 |
|------|-------------|-----------|
| 1 | //Iterative use of getchar function to read a string | 输入一行文本： |
| 2 | #include<stdio.h> | 我们可以改变命运！ |
| 3 | main() | 你输入的文本是： |
| 4 | { | 我们可以改变命运！ |
| 5 | char ch, line[50]; | |
| 6 | int loc=0; | |
| 7 | printf("Enter a line of text:\n"); | |
| 8 | while((ch=getchar())!='\n') | |
| 9 | line[loc++]=ch; | |
| 10 | line[loc]='\0'; | |
| 11 | printf("The text you entered is:\n%s",line); | |
| 12 | } | |

程序 6-12 | 一个用于说明使用 getchar 函数读取字符串的程序

| 行 | Prog 6-13.c | 输出窗口 |
|------|-------------|-----------|
| 1 | //Use of gets function to read a string | 输入一种编程语言的名称 |
| 2 | #include<stdio.h> | Visual Basic |
| 3 | main() | 第一种编程语言是 Visual Basic |
| 4 | { | 输入另一种编程语言的名称 |
| 5 | char plang[50]; | Visual C# |
| 6 | printf("Enter name of a programming language\n"); | 第二种编程语言是 Visual C# |
| 7 | gets(plang); | 备注： |
| 8 | printf("First programming language is %s\n",plang); | • gets 函数可用于读取多单词字符串。 |
| 9 | printf("Enter name of another programming language\n"); | • 由于 gets 函数返回输入字符串的指针，因此它可以作为 printf 函数的参数使用（如第 10 行所示） |
| 10 | printf("Second programming language is %s\n",gets(plang)); | |
| 11 | } | |

程序 6-13 | 一个用于说明使用 gets 函数读取字符串的程序

关于 gets 函数的重要要点如下：

- a. 与 scanf 函数不同，gets 函数会读取整行文本，直到遇到换行字符为止，遇到其他任何空白字符时不会停止。

- b. 因此，gets 函数适用于读取多单词字符串。

关于上述输入函数的重要要点如下：

- a. 输入函数分为缓冲输入函数和非缓冲输入函数。

- b. 在缓冲输入中，给定的输入会保存在一个称为缓冲区的临时内存区域中，并在按下回车键时传输到程序。按下的回车键也会以换行字符的形式传输到程序，程序必须对其进行处理。

