

变量。请注意，变量的地址被强制转换为指向 char 类型的指针。这是因为，write 函数不关心变量的类型。它只要求以字节形式提供数据。该函数将变量的内容写入由对象 fout 表示的文件。

### EXAMPLE

```
emp e;
ofstream fout("emp.dat", ios::binary);
fout.write((char *) &e, sizeof(e));
```

这将对象 e 的内容写入文件 emp.dat。

ifstream 提供了成员函数 read()，用于从文件中读取二进制数据。

其用法语法如下：

```
fin.read((char*) &variable, sizeof(variable));
```

fin 是 ifstream 类型的对象。该函数从由对象 fin 表示的文件中读取一条记录到对象 e。

### EXAMPLE

```
emp e;
ifstream fin("emp.dat", ios::binary);
fin.read((char*) &e, sizeof(e));
```

这将从文件 emp.dat 中读取一条员工记录到对象 e。

## 程序 18.4 创建包含员工详细信息的文件并显示其内容

```
#include <fstream.h>
#include <iomanip.h>
class emp
{
private:
    int empno;
    char name[20];
    float salary;
public:
    void get()
    {
        cout << "Enter empno, name and salary \n";
        cin >> empno >> name >> salary;
    }
    void display()
    {
        cout << setw(6) << empno << setw(12) << name
             << setw(8) << salary << "\n";
    }
};

int main(void)
{
    ofstream fout;
    emp e;
    int i, n;
    fout.open("emp.dat", ios::binary);
    cout << "Enter the number of employees \n";
    cin >> n;
    cout << "Enter " << n << " Employees details \n";
    for(i = 1; i <= n; i++)
    {
        e.get();
        fout.write((char*) &e, sizeof(e));
    }
    fout.close();
    ifstream fin;
    fin.open("emp.dat", ios::binary);
    fin.read((char*) &e, sizeof(e));
    while(!fin.eof())
    {
        e.display();
        fin.read((char*) &e, sizeof(e));
    }
    fin.close();
    return 0;
}
```

### 输入-输出：

请输入员工人数
2
请输入 2 名员工的详细信息
请输入 empno、姓名和薪水
121 Nishu 2300
请输入 empno、姓名和薪水
122 Harsha 4500
文件 emp.dat 的内容
121 Nishu 2300
122 Harsha 4500

### 说明

在程序 18.4 中，类 emp 定义了三个成员数据：类型为 int 的 empno、类型为 char 数组的 name 和类型为 float 的 salary。类的成员函数 get() 和 display() 用于接受员工的详细信息并显示它们。

在 main() 中，fout 被声明为 ofstream 类型的对象，用于表示程序中正在创建的文件 emp.dat。语句 fout.open("emp.dat", ios::binary); 以二进制输出模式打开文件 emp.dat，对象 fout 现在将表示该文件。对象 fout 用于将员工详细信息写入文件。以下代码段负责接受 n 名员工的详细信息并将其写入文件：

```
for(i = 1; i <= n; i++)
{
    e.get();
    fout.write((char*) &e, sizeof(e));
}
```

请注意，e 是类 emp 类型的对象，e.get() 接受员工的详细信息，语句 fout.write((char*) &e, sizeof(e)); 将对象 e 的内容写入由对象 fout 表示的文件。循环完成后，n 名员工的详细信息被写入文件。然后通过语句 fout.close(); 关闭文件。

fin 被声明为 ifstream 类型的对象，并用于表示刚刚创建的文件 emp.dat，通过语句 fin.open("emp.dat", ios::binary); 以输入模式打开。然后我们读取文件，并使用以下代码段显示文件中的员工记录：

```
fin.read((char*) &e, sizeof(e));
while (!fin.eof())
{
    e.display();
    fin.read((char*) &e, sizeof(e));
}
```

读取并显示所有记录后，通过语句 fin.close(); 关闭文件。

在二进制文件中搜索所需数据：程序 18.5 在之前程序创建的员工文件 emp.dat 中搜索员工。

## 程序 18.5 在 emp.dat 中搜索员工

```
#include <fstream.h>
#include <iostream.h>
class emp
{
private:
    int empno;
    char name[20];
    float salary;
public:
    void get()
    {
        cout << "Enter empno, name and salary \n";
        cin >> empno >> name >> salary;
    }
    void display()
    {
        cout << setw(6) << empno << setw(12) << name
             << setw(8) << salary << "\n";
    }
    int is_empno_equal(int eno)
    {
        return empno == eno;
    }
};

int main(void)
{
    ifstream fin("emp.dat", ios::binary);
    int eno, flag = 0;
    emp e;

    cout << "Enter eno \n";
    cin >> eno;

    while(fin.read((char*)&e, sizeof(e)))
    {
        if (e.is_empno_equal(eno))
        {
            flag = 1;
            break;
        }
    }

    if (flag)
        cout << "Employee with empno " << eno << " is found";
    else
        cout << "Employee with empno " << eno << " is not found";

    return 0;
}
```

输入-输出：
请输入 eno
121
找到 empno 为 121 的员工

### 说明

在程序 18.5 中，类 emp 提供了一个新的成员函数 is_empno_equal()。该函数的目的是检查作为参数传递给函数的 eno 是否与调用该函数的对象的 empno 匹配。如果匹配，函数返回 1（true）。否则返回 0（false）。该函数在搜索操作期间被调用。

文件 emp.dat 通过语句 ifstream fin("emp.dat", ios::binary) 以读取模式打开。我们假设文件中的 empno 互不相同，并通过 empno 搜索员工。eno 和 flag 被声明为 int 类型的变量。变量 eno 用于接受要搜索的员工的 empno，变量 flag 用于确定所需员工是否在文件中找到。我们首先假设员工不在文件中，通过将其初始化为 0（false）来实现。要搜索的员工的 empno 被接受到整型变量 eno 中。负责搜索的代码段如下：

```
while (fin.read((char*) &e, sizeof(e)))
{
    if (e.is_empno_equal(eno))
    {
        flag = 1;
        break;
    }
}
```

该代码段开始读取文件中的每条记录，并检查记录中的 empno 值是否等于 eno。如果相等，则将值 1（true）赋给变量 flag 并终止循环。循环退出后，我们检查 flag 的值。如果发现为 1，则显示所需员工在文件中找到。否则，显示未找到该员工。

请注意，语句 fin.read((char*) &e, sizeof(e)) 用作测试表达式。这是完全有效的，因为 istream 类的成员函数 read() 在成功时返回 istream 类型的引用。失败时返回 0，即当到达文件末尾时。

## 18.7.2 二进制文件的随机访问（seekg() 和 seekp() 成员函数）

迄今为止编写的所有用于读取文件内容的程序都采用了顺序访问模式。也就是说，内容是从文件开头开始，以串行方式读取直到到达文件末尾。在大多数编程场景中，我们需要直接访问文件中特定位置的内容。这被称为文件的随机访问。流类提供了以下支持此功能的成员函数。

每个文件关联两个指针。一个称为 get 指针，另一个称为 put 指针。get 指针用于跟踪输入文件中读取操作应从中开始的字节位置，put 指针用于跟踪输出文件中写入操作应从中开始的字节位置。

当文件以输入目的打开时，文件的 get 指针会自动定位到文件的第一个字节（第零个字节），如下图所示。请注意，对于大小为 n 字节的文件，编号从 0 开始，到 n – 1 结束。

输入文件 "text.dat"

| 字节号 | 0 | 1 | 2 | 3 | ... | n-1 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | x | y | z | p | ... | m |

Get 指针 ^

同样，当文件以输出目的打开时，文件的 put 指针会自动定位到文件的第一个字节（第零个字节）。

