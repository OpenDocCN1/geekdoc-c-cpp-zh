

```
cout << "Volume of cylinder1 : " << volume << endl;
volume = cylinder2.getVolume();
cout << "Volume of cylinder2 : " << volume << endl;
// Add two objects using overloaded operator +, and get and print volume
cylinder3 = cylinder1 + cylinder2;
volume = cylinder3.getVolume();
cout << "Volume of cylinder3 : " << volume << endl;
// Subtract two object as follows:
cylinder3 = cylinder1 - cylinder2;
// get and print volume of cylinder 3
volume = cylinder3.getVolume();
cout << "Volume of cylinder3 : " << volume << endl;
if (cylinder1 > cylinder2) // using overloaded operator >
    cout << "cylinder1 volume is greater than cylinder2 volume"<< endl;
else
    cout<<"cylinder1 volume isn't greater than cylinder2 volume"<< endl;
return 0;
}
```

在主程序中，我们在以下语句中使用重载运算符：

```
cylinder3 = cylinder1 + cylinder2;
cylinder3 = cylinder1 - cylinder2;
if (cylinder1 > cylinder2)
```

程序的输出如下：

```
Volume of cylinder1 : 392.699
Volume of cylinder2 : 502.655
Volume of cylinder3 : 3817.04
Volume of cylinder3 : -15.708
cylinder1 volume is greater than cylinder2 volume
```

在第二个示例中，我们定义了一个 Days 类；它包含一个枚举类型变量，可取以下值：Sun、Mon、Tue、Wed、Thu、Fri 和 Sat。我们想要定义一个递增运算 ++，它可以将 Mon 改为 Tue，Tue 改为 Wed，Sat 改为 Sun。

在此示例中，我们分别使用以下两行代码进行前置 ++ 运算符重载和后置 ++ 运算符重载：

```
Days operator++();
Days operator++(int)
```

第一个定义没有参数，表示 ++ 将放置在对象之前；第二个定义有一个 int 类型参数，表示 ++ 将放置在对象之后。

```
#include <iostream>
using namespace std;
typedef enum { Sun = 0, Mon, Tue, Wed, Thu, Fri, Sat } DayType;
class Days {
private:
    DayType day;
public:
    Days() { day = Sun; } // constructor without parameter
    Days(DayType d) { day = d; } // constructor with a parameter
    DayType getDay(void) { return day; }
    void setDay(DayType d) { if (d >= Sun && d <= Sat) this->day = d; }
    void display() {
        switch (day) {
        case Sun: cout << "Sun" << endl; break;
        case Mon: cout << "Mon" << endl; break;
        case Tue: cout << "Tue" << endl; break;
        case Wed: cout << "Wed" << endl; break;
        case Thu: cout << "Thu" << endl; break;
        case Fri: cout << "Fri" << endl; break;
        case Sat: cout << "Sat" << endl; break;
        default: cout << "Incorrect day" << endl;
        }
    }

// Overload prefix ++ operator to add one to Days object: ++days.
Days operator++() {
    Days days(day); // Save the original value
    switch (this->day) {
    case Sun: this->day = Mon; break;
    case Mon: this->day = Tue; break;
    case Tue: this->day = Wed; break;
    case Wed: this->day = Thu; break;
    case Thu: this->day = Fri; break;
    case Fri: this->day = Sat; break;
    case Sat: this->day = Sun; break;
    default: cout << "Incorrect day" << endl;
    }
    days.day = this->day; // What happens if remove this line of code?
    cout << "For debugging: the value that prefix ++ returns is: "
    << days.day << endl;
    return days; // return the value that has been increased
}

// Overload postfix ++ operator to add one to Days object: days++.
Days operator++(int) { // This parameter indicates ++ follows a parameter
    Days days(day); // Save the original value
    switch (this->day) {
    case Sun: this->day = Mon; break;
    case Mon: this->day = Tue; break;
    case Tue: this->day = Wed; break;
    case Wed: this->day = Thu; break;
    case Thu: this->day = Fri; break;
    case Fri: this->day = Sat; break;
    case Sat: this->day = Sun; break;
    default: cout << "Incorrect day" << endl;
    } // The value in the this object has been changed.
    cout << "For debugging: the value that postfix ++ returns is: "
    << days.day << endl;
    return days; // return the value before the changes.
};

int main() {
    Days day1(Mon), day2, day3;
    day2.setDay(Sat);
    day3.setDay(Sun);
    cout << "The days before ++ operations" << endl;
    day1.display();
    day2.display();
    day3.display();
    ++day1; ++day2; ++day3;
    cout << "The days after prefix ++ operations" << endl;
    day1.display();
    day2.display();
    day3.display();
    day1++; day2++; day3++;
    cout << "The days after postfix ++ operations" << endl;
    day1.display();
    day2.display();
    day3.display();
    return 0;
}
```

请注意前置递增和后置递增定义中的区别。区别在于前置递增返回修改后的对象，而后置递增返回更改前的对象。在两种操作中，对象都会被更改。

在主程序中，我们分别在以下语句中使用重载运算符，即前置递增和后置递增：

```
++day1; ++day2; ++day3;
day1++; day2++; day3++;
```

程序的输出如下。请注意，递增后 Sun 变为 Mon，这正是我们想要的。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_216_0.png)

在两个 ++ 运算符定义的 return 语句之前，还会打印调试信息。此调试信息显示，前置递增运算符定义中的返回值与调用 display() 函数后打印的值相同，因为值是预递增的。然而，后置递增运算符定义中的返回值与调用 display() 函数后打印的值不同，因为在运算符定义中返回值尚未递增。输出还显示，如果直接打印枚举值，则会以整数形式打印。要打印单词值，我们需要使用 switch 语句将整数映射到其单词值。

附录 B 中的表 B.4 列出了 C/C++ 运算符的完整列表、优先级、描述和结合性。表格描述部分还标明了无法重载的运算符。

## 3.6 C++ 中的文件操作

在第 2 章中，我们讨论了 C 语言中标准输入/输出、文件和文件操作的基本概念。请复习第 2.5 节中关于基本概念的讨论，这些概念也适用于 C++ 文件操作。在本节中，我们讨论 C++ 特有的文件操作。

### 3.6.1 C++ 中的文件对象和操作

C++ 提供了一组不同的流类来执行输入/输出和文件操作。

- ofstream: 用于写入文件的流类。
- ifstream: 用于从文件读取的流类。
- fstream: 用于同时从文件读取和写入文件的流类。

这些类派生自库类 istream 和 ostream。如同标准输入和输出，我们已使用过它们的对象 cin 和 cout：cin 是 istream 类的对象，cout 是 ostream 类的对象。这些类包含成员函数 open、is_open 和 close。在本节中，我们将使用这些类进行一般文件读写操作。与标准输入和输出的唯一区别在于，我们不再使用默认文件名 stdin 和 stdout，而是为读取或写入指定不同的文件名。与 C 语言文件操作一样，您也可以为不同类型的读写指定选项。表 3.4 显示了可用的操作。

| ios::in | 用于输入操作打开文件。如果使用 ifstream 类，则不需要此选项。 |
| :--- | :--- |
| ios::out | 用于输出操作打开文件。如果使用 ofstream 类，则不需要此选项。 |
| ios::binary | 以二进制模式打开。 |
| ios::ate | 将光标位置设置在文件末尾以进行读取或写入。 |
| ios::app | 写入操作在文件末尾执行，将内容追加到文件当前内容中。 |
| ios::trunc | 如果文件已打开用于输出操作且文件已存在，则其先前的内容将被删除并替换为新内容。 |

表 3.4. C++ 文件操作选项

以下程序展示了一个 C++ 链表程序的一部分，该程序在退出前将链表保存到文件中，从文件加载数据，并在启动时创建链表。

```
#include <iostream>
#include <fstream> // include ifstream and ofstream classes
#include <string>
using namespace std;
class Contact {
public:
    string name;
    int phone;
    Contact *next;
};
Contact *head = NULL;
int save_file(string myFileName); // myFileName is "SavedList"
void load_file(string myFileName); // myFileName is "SavedList"

void load_file(string myFileName) { // myFileName is "contactFile"
    int count = 0;
    Contact * temp = head; // head is global
    ifstream myFileVar; // declare a variable of File type
    myFileVar.open (myFileName); // open the same file name
    if(myFileVar.is_open()) {
        myFileVar >> count; // read count from file
        for (int i = 0; i < count; i++) {
            Contact* temp= new Contact();
            myFileVar >> temp->name;
            myFileVar >> temp->phone;
            temp->next = head;
            head = temp;
        }
        myFileVar.close();
    }
}
```

