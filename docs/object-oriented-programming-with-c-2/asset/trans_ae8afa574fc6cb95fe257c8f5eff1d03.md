
当我们使用指向基类型的指针来访问基类的公共成员时，该指针指向基类型的对象；而当该指针指向派生类型的对象时，用来访问派生类的公共成员。虚函数的概念正是为此而引入的。

通过在基类函数的声明中使用关键字 virtual 即可实现这一目标。程序 16.9 对此进行了说明。

## 程序 16.9 说明虚函数

```cpp
#include <iostream.h>

class alpha
{
    protected:
    int a;
    public:
    alpha(int i = 0)
    {
        a = i;
    }
    virtual void display()
    {
        cout << "a = " << a << "\n";
    }
};

class beta : public alpha
{
    private:
    int b;
    public:
    beta(int j = 0)
    {
        b = j;
    }

    void display()
    {
        cout << "b = " << b << "\n";
    }
};

int main(void)
{
    alpha a1(10), *ap;
    beta b1(20);
    ap = a1;
    ap->display();
    ap = &b1;
    ap->display();
    return 0;
}
```

### 输入-输出：
a = 10
b = 20

### 说明

在程序 16.9 中，alpha 是基类，beta 是其派生类。alpha 中的成员函数 display() 被声明为虚函数，且在派生类 beta 中也定义了同名函数。指向基类型的指针（alpha* ap）被指向 a1（alpha 类型的对象），然后调用 ap->display() 来显示 a1 的成员数据。该 display() 来自基类 alpha。将同一指针赋为对象 b1（beta 类型的对象）的地址，并调用 ap->display() 来显示对象 b1 的成员数据。该 display() 来自派生类 beta。之所以能够实现这一点，是因为基类 alpha 中的同名函数已被声明为虚函数。

从程序 16.9 可以观察到，被选中执行的成员函数取决于指针的内容，而非指针的类型。函数调用在程序运行期间解析，因此这种现象称为运行时多态性（runtime polymorphism）或后期绑定（late binding）或动态绑定（dynamic binding）。

## 16.10 纯虚函数与抽象类

我们刚刚了解到，运行时多态性是通过在基类中使用虚函数并在派生类中重定义同名函数来实现的。很多时候，基类中的虚函数几乎不执行任何操作，但它们应包含在基类中，而派生类中的同名函数则被定义以执行所需任务。在这种情况下，我们仅在基类中嵌入虚函数的原型，后跟“=0”。这些函数称为纯虚函数。纯虚函数也被称为“什么都不做”的函数。

程序 16.10 说明了纯虚函数的用法。

## 程序 16.10 说明纯虚函数

```cpp
#include <iostream.h>
class account
{
protected:
int accno;
char name[20];
public:
    virtual void get() = 0;
    virtual void display() = 0;
};

class sb_acc : public account
{
    private:
    float roi;
    public:
    void get()
    {
    cout << "Enter accno, name and roi \n";
    cin >> accno >> name >> roi;
    }
    void display()
    {
    cout << "Account Number = " << accno << "\n";
    cout << "name = " << name << "\n";
    cout << "Rate of Interest = " << roi << "\n";
    }
};

class cur_acc : public account
{
    private:
    float odlimit;
    public:
    void get()
    {
    cout << "Enter accno, name and odlimit \n";
    cin >> accno >> name >> odlimit;
    }
    void display()
    {
    cout << "Account Number = " << accno << "\n";
    cout << "name = " << name << "\n";
    cout << "OD Limit = " << odlimit << "\n";
    }
};

int main(void)
{
    account *ap;
    sb_acc s;
    cur_acc c;
    ap = &s;
    ap->get();
    ap->display();

    ap = &c;
    ap->get();
    ap->display();

    return 0;
}
```

### 输入-输出：
Enter accno, name and roi
12343 John 7

Account Number = 12343
name = John
Rate of Interest = 7

Enter accno, name and odlimit
12876 Jacob 25000

Account Number = 12876
name = Jacob
OD Limit = 25000

### 说明

在程序 16.10 中，类 account 定义了成员数据 accno 和 name，以供派生类继承。成员函数 get() 和 display() 被声明为纯虚函数。请注意，它们没有定义。类 sb_acc 从 account 类派生，并拥有 roi 作为其自身成员数据。成员函数 get() 和 display() 用于接受和显示类 sb_acc 对象的 accno、name 和 roi。类 cur_acc 从 account 类派生，并拥有 odlimit 作为其自身成员数据。成员函数 get() 和 display() 用于接受和显示类 cur_acc 对象的 accno、name 和 odlimit。

在 main() 中，ap 被声明为指向 account 类型（基类型）的指针。s 和 c 分别被声明为 sb_acc 和 cur_acc 类型的对象。最初将 s 的地址赋给 ap。s 的成员数据（从 account 继承的成员数据及其自身成员数据）通过语句 ap->get() 接受，并通过语句 ap->display() 显示。请注意，get() 和 display() 来自 sb_acc 类。这是因为基类 account 中的同名函数已被设为虚函数。对象 c 也适用类似论点。

### 要点：

- 1. 基类和派生类中同名函数的签名应相同，才能使基类中的成员函数成为虚函数。
- 2. 没有定义的虚函数称为纯虚函数。纯虚函数的原型以 "=0" 结尾。
- 3. 包含纯虚函数的类称为抽象类，不能实例化。

## 16.11 对象切割

如果 A 是一个类，B 是从类 A 派生的另一个类，我们可以将 B 类型的对象赋给 A 类型的对象（但是，反向赋值是不允许的），这种赋值会导致一种称为对象切割的现象。

程序 16.11 对此进行了说明。

## 程序 16.11 说明对象切割

```cpp
#include <iostream.h>
#include <conio.h>

class alpha
{
    protected:
        int i;
    public:
        alpha()
        {
            i = 10;
        }
        void display()
        {
            cout << "i = " << i << "\n";
        }
        ~alpha()
        {
        }
};

class beta : public alpha
{
    private:
        int j;
    public:
        beta() : alpha()
        {
            j = 20;
        }
        void display()
        {
             alpha::display();
             cout << "j = " << j << "\n";
        }
        ~beta()
        {
        }
};
int main(void)
{
    clrscr();
    alpha a;
    beta b;
    cout << "size of a " << sizeof(a) << "\n";
    a.display();
    cout << "size of b " << sizeof(b) << "\n";
    b.display();
    a = b;
    cout << "size of a " << sizeof(a) << "\n";
    a.display();
    getch();
    return 0;
}
```

### 输入-输出：
size of a 2
i = 10
size of b 4
i = 10
j = 20
size of a 2
i = 10

### 说明

在程序 16.11 中，类 alpha 定义了整型成员数据 i、一个用于初始化类对象成员数据的构造函数、一个用于显示类对象成员数据值的成员函数 display() 以及析构函数。类 beta 从类 alpha 派生，包含其自身的 int 类型成员数据 j、一个构造函数以及 display() 来显示类对象的成员数据。请注意，这里调用了 alpha 类的 display()。

在 main() 中，a 和 b 分别被声明为 alpha 类型和 beta 类型的对象。显示了两个对象的大小和值。请注意，a 的大小为 2，b 的大小为 4。这是因为 alpha 类的对象 a 具有一个 int 类型的成员数据，而 beta 类的对象 b 具有两个 int 类型的成员数据（一个是其自身的，另一个是其基类 alpha 的）。语句 a = b; 将 beta 类型的对象 b 赋给 alpha 类型的对象 a。如前所述，对象 b 关联了两个整数值（其成员数据 j 和继承的 alpha 类成员数据 i）。但该赋值仅将继承的成员数据赋给 a，因为对象 a 无法容纳 b 的两个成员。这种效果称为对象切割，因为当对象 b 被赋给 alpha 类型的对象 a 时，据说对象 b 被“切割”了。

注意：将派生类对象赋给基类对象是可能的。但反之则不允许。

## 16.12 构造函数、析构函数与继承

我们知道，类的构造函数和析构函数是类的特殊成员函数。它们会为类的对象隐式调用。构造函数会隐式调用，并有助于创建对象（即为成员数据分配所需的内存量并为其设置值）；当类的对象超出作用域时，类的析构函数会被隐式调用，销毁对象，从而释放对象所占用的内存块。当我们使一个类（派生类）继承另一个类（基类）的功能，且两者都提供构造函数和析构函数时，由于我们要实例化派生类的对象，因此值得注意的一点是基类和派生类中构造函数和析构函数的执行顺序。当声明派生类对象时，基类的构造函数先执行，然后派生类的构造函数执行。但是，基类和派生类析构函数的执行顺序是相反的。当对象超出作用域时，派生类的析构函数先执行，然后是基类的析构函数。程序 16.12 说明了这一点。

## 程序 16.12 单层继承

```cpp
#include <iostream.h>
#include <conio.h>

class alpha
{
    public:
    alpha()
    {
        cout << " constructor in alpha class \n";
    }
    ~alpha()
    {
        cout << " destructor in alpha class \n";
    }
};

class beta : public alpha
```
