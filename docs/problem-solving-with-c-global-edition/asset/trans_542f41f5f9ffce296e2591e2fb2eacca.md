

我们以相同的方式书写它们，并模糊了这一区别，但在 C++ 程序中，这一区别不能被忽略。如果要进行算术运算，你需要 1234，而不是 "1234"。如果要在表示一千二百三十四的数字中添加逗号，那么你想将 C 字符串 "1234" 改为 C 字符串 "1,234"。在设计数值输入时，将输入读取为字符串、编辑字符串，然后再将字符串转换为数字，这通常很有用。例如，如果你希望程序读取金额，输入可能以美元符号开头，也可能不是。如果程序读取百分比，输入末尾可能有百分号，也可能没有。如果程序将输入读取为字符串，它可以将字符串存储在 C 字符串变量中，并删除任何不需要的字符，只留下由数字组成的 C 字符串。然后，你的程序需要将这个由数字组成的 C 字符串转换为数字，这可以使用预定义函数 atoi 轻松完成。

函数 atoi 接受一个 C 字符串作为参数，并返回与该 C 字符串对应的 int 值。例如，atoi("1234") 返回整数 1234。如果参数不对应 int 值，则 atoi 返回 0。例如，atoi("#37") 返回 0，因为字符 '#' 不是数字。你将 atoi 读作 "A to I"，这是 "alphabetic to integer" 的缩写。函数 atoi 位于头文件为 cstdlib 的库中，因此任何使用它的程序都必须包含以下指令：

```
#include <cstdlib>
```

## C 字符串转数字函数

函数 atoi、atol 和 atof 可用于将由数字组成的 C 字符串转换为相应的数值。函数 atoi 和 atoll 将 C 字符串转换为整数。atoi 和 atol 之间的唯一区别是，atoi 返回 int 类型的值，而 atol 返回 long 类型的值。函数 atof 将 C 字符串转换为 double 类型的值。如果 C 字符串参数（对于任一函数）使得无法进行转换，则函数返回零。例如

```
int x = atoi("657");
```

将 x 的值设置为 657，以及

```
double y = atof("12.37");
```

将 y 的值设置为 12.37。

任何使用 atoi 或 atof 的程序都必须包含以下指令：

```
#include <cstdlib>
```

如果你的数字太大，无法作为 int 类型的值，你可以将它们从 C 字符串转换为 long 类型的值。函数 atol 执行与函数 atoi 相同的转换，只不过 atol 返回 long 类型的值，因此可以容纳更大的整数值（在系统对此有顾虑的情况下）。

显示 8.2 包含名为 read_and_clean 的函数定义，该函数读取一行输入并丢弃除数字 '0' 到 '9' 之外的所有字符。然后，该函数使用 atoi 函数将“清理后”的由数字组成的 C 字符串转换为整数值。正如示例程序所示，你可以使用此函数读取金额，用户是否包含美元符号无关紧要。同样，你可以读取百分比，用户是否输入百分号也无关紧要。虽然输出看起来 read_and_clean 函数只是删除了某些符号，但实际情况不止于此。生成的值是一个真正的 int 值，可以在程序中作为数字使用；它不是由字符组成的 C 字符串。

显示 8.2 中所示的 read_and_clean 函数将删除输入字符串中的任何非数字字符，但它无法检查剩余的数字是否会产生用户心中想要的数字。应该给用户机会查看最终值并确认是否正确。如果值不正确，应该给用户机会重新输入。在显示 8.3 中，我们在另一个名为 get_int 的函数中使用了 read_and_clean 函数，该函数将接受用户输入的任何内容，并允许用户重新输入，直到她或他对从输入字符串计算出的数字满意为止。这是一个非常健壮的输入过程。（函数 get_int 是显示 6.7 中给出的同名函数的改进版。）

显示 8.2 中的 read_and_clean 函数和显示 8.3 中的 get_int 函数是你通过将数值输入读取为字符串值而可以设计的各种输入函数的示例。本章末尾的编程项目 3 要求你定义一个类似于 get_int 的函数，用于读取 double 类型的数字，而不是 int 类型的数字。要编写该函数，最好有一个预定义函数，可以将字符串值转换为 double 类型的数字。幸运的是，预定义函数 atof（同样位于头文件为 cstdlib 的库中）正好可以做到这一点。例如，atof("9.99") 返回 double 类型的值 9.99。如果参数不对应 double 类型的数字，则 atof 返回 0.0。你将 atof 读作 "A to F"，这是 "alphabetic to floating point" 的缩写。请回顾，带有小数点的数字通常被称为浮点数，因为计算机在内存中存储这些数字时处理小数点的方式。

### 显示 8.2 C 字符串转整数（第 1 部分，共 2 部分）

```
1 //Demonstrates the function read_and_clean.
2 #include <iostream>
3 #include <cstdlib>
4 #include <cctype>
5
6 void read_and_clean(int& n);
7 //Reads a line of input. Discards all symbols except the digits. Converts
8 //the C string to an integer and sets n equal to the value of this integer.
9
10 void new_line( );
11 //Discards all the input remaining on the current input line.
12 //Also discards the '\n' at the end of the line.
13
14 int main( )
15 {
16     using namespace std;
17     int n;
18     char ans;
19     do
20     {
21         cout << "Enter an integer and press Return: ";
22         read_and_clean(n);
23         cout << "That string converts to the integer " << n << endl;
24         cout << "Again? (yes/no): ";
25         cin >> ans;
26         new_line( );
27     } while ( (ans != 'n') && (ans != 'N') );
28     return 0;
29 }
30
31 //Uses iostream, cstdlib, and cctype:
32 void read_and_clean(int& n)
33 {
34     using namespace std;
35     const int ARRAY_SIZE = 6;
36     char digit_string[ARRAY_SIZE];
37
38     char next;
39     cin.get(next);
40     int index = 0;
41     while ( next != '\n' )
42     {
43         if ( (isdigit(next)) && (index < ARRAY_SIZE - 1) )
44         {
45             digit_string[index] = next;
46             index++;
```

### 显示 8.2 C 字符串转整数（第 2 部分，共 2 部分）

```
cin.get(next);
}
digit_string[index] = '\0';
n = atoi(digit_string);
}
//Uses iostream:
void new_line()
{
    using namespace std;
    //The rest of the definition of new_line is given in Display 6.7
```

### 示例对话

输入一个整数并按回车：$ 100
该字符串转换为整数 100
再来一次？(是/否): yes
输入一个整数并按回车：100
该字符串转换为整数 100
再来一次？(是/否): yes
输入一个整数并按回车：99%
该字符串转换为整数 99
再来一次？(是/否): yes
输入一个整数并按回车：23% &&& *12
该字符串转换为整数 23312
再来一次？(是/否): no

### 显示 8.3 健壮输入函数（第 1 部分，共 2 部分）

```
//Demonstration program for improved version of get_int.

#include <iostream>
#include <cstdlib>
#include <cctype>
void read_and_clean(int& n);
//Reads a line of input. Discards all symbols except the digits. Converts
//the C string to an integer and sets n equal to the value of this integer.
void new_line();
//Discards all the input remaining on the current input line.
//Also discards the '\n' at the end of the line.
void get_int(int& input_number);
//Gives input_number a value that the user approves of.
```

### 显示 8.3 健壮输入函数（第 2 部分，共 2 部分）

```
int main( )
{
    using namespace std;
    int input_number;
    get_int(input_number);
    cout << "Final value read in = " << input_number<<endl;
    return 0;
}

//Uses iostream and read_and_clean:
void get_int(int& input_number)
{
    using namespace std;
    char ans;
    do
    {
        cout << "Enter input number: ";
        read_and_clean(input_number);
        cout << "You entered " << input_number
             << " Is that correct? (yes/no): ";
        cin >> ans;
        new_line( );
    } while (ans != 'y' && ans != 'Y');
}

//Uses iostream, cstdlib, and cctype:
void read_and_clean(int& n)
//The rest of the definition of read_and_clean is given in Display 8.2.
//Uses iostream:
void new_line( )
//The rest of the definition of new_line is given in Display 8.2.
```

### 示例对话

```
Enter input number: $57
You entered 57 Is that correct? (yes/no): no
Enter input number: $77*5xa
You entered 775 Is that correct? (yes/no): no
Enter input number: 77
You entered 77 Is that correct? (yes/no): no
Enter input number: $75
You entered 75 Is that correct? (yes/no): yes
Final value read in = 75
```

