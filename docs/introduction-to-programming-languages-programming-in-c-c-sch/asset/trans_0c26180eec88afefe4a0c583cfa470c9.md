

```
front = 0;
return true;
}
```

```
int PriQueue::getMax(void) { // get & remove max value from priority queue
int i, max, imax;
if (front < rear) {
    max = buffer[front];
    imax = front; // imax holds the index of current max value
    for (i=front;i<rear;i++) {
        if (max < buffer[i]) {
            max = buffer[i];
            imax = i;
        }
    }
    for (i=imax;i<rear-1;i++)
        buffer[i]=buffer[i+1]; // remove the max value
    rear = rear - 1;
    return max;
}
else {
    cout<< "Error: Queue empty"<<endl;
    return -1;
}
}
```

```
void main() {
    // main function must be outside any class
    Queue Q1(5); // will call constructor Queue(int)
    Q1.enqueue(2); // insert 2 into Q1
    Q1.enqueue(8); // insert 8 into Q1
    int x = Q1.dequeue();
    int y = Q1.dequeue();
    cout << "x = " << x << " y = " << y << endl;
    Queue *Q2 = new Queue(4); // will call constructor Queue(int)
    Q2->enqueue(12); // insert 12 into Q2
    Q2->enqueue(18); // insert 18 into Q2
    x = Q2->dequeue();
    y = Q2->dequeue();
    cout << "x = " << x << " y = " << y << endl;
    PriQueue *Q3 = new PriQueue(4); // will call constructor Queue(int)
    Q3->enqueue(12); // insert 12 into Q3
    Q3->enqueue(18); // insert 18 into Q3
    Q3->enqueue(14); // insert 14 into Q3
    x = Q3->getMax();
    y = Q3->getMax();
    cout << "x = " << x << endl << "y = " << y << endl;
    delete Q2; Q2 = NULL;
    delete Q3; Q3 = NULL;
}
```

## 3.2 类定义与组成

类是 C++ 程序的基本构建块。一个类由若干类成员组成。成员可以是数据成员或函数成员（也称为成员函数或方法）。

### 3.2.1 类定义

类定义的语法如图 3.1 所示。成员的访问权限有三个级别。如果成员前加有 public 访问权限，则该成员可以被类内外的任何函数访问。如果成员前没有加访问权限（默认访问权限）或加有 private 访问权限，则该成员只能被同一类中的成员函数访问。如果成员前加有 protected 访问权限，则该成员只能被同一类及其继承类（派生类）中的成员函数访问。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_164_0.png)

图 3.1. 类定义的语法图。

public 和 protected 访问权限允许满足条件的类组进行访问。C++ 还允许一个类通过定义友元访问来向任何特定的类或函数授予访问权限。例如，当你定义类 A 时，可以将类 B 和函数 C 列为友元。然后，类 B 中的所有函数和函数 C 都将能够访问 A 中的所有 public、protected 和 private 数据及函数。换句话说，友元函数拥有与类内函数相同的访问权限。请注意，友元关系不是双向的。如果类 A 将类 B 列为友元，则类 B 中的所有函数都可以访问类 A 中的所有成员。但是，类 B 中的函数不能访问 protected 和 private 成员。以下代码展示了声明友元类的示例。

```
#include <iostream>
using namespace std;
class Circle {
friend class Cylinder; // Declare class Cylinder as a friend
private:
double radius;
double area(double r) { return 3.1416*r*r; }
};
```

```
class Cylinder {
public:
    double volume(Circle &c, double r, double h) {
        double a = c.area(r); // area function is private in Circle class
        return a*h ;
    };
};

void main() {
    double v, r = 5, h = 10 ;
    Circle c;
    Cylinder y ;
    v = y.volume(c, r, h) ;
    cout << "cylinder volume = " << v << endl ;
    // The program will output: cylinder volume = 785.4
}
```

现在我们将检查第 3.1 节中给出的 Queue 示例中的类定义。在此示例中，我们定义了一个 Queue 类，它包含若干数据成员和函数成员。其中有一个数据成员是 private 的。有三个数据成员是 protected 的。所有函数成员都声明为 public，以便程序中的所有函数都可以访问它们。

在上一章中，我们讨论过 C 结构体由若干数据成员组成。正如你在 C++ 类的定义中所见，当满足以下条件时，C 结构体是类的一种特殊情况：

- 只有数据成员，没有成员函数；
- 所有成员都是 public 成员。

如果你熟悉 Java，可以看到两种语言的类定义相似。但是，C++ 允许你将成员函数的实现部分放在类之外，通过使用作用域解析运算符将规范（函数声明）与实现（函数体）分开。

### 3.2.2 作用域解析运算符

在 Java 中，成员函数（方法）的实现始终位于类定义内部。在 C++ 中，它们可以位于类定义内部（用于短函数）或类定义外部（用于较长函数）。将函数实现放在类中更高效，因为我们节省了跳转到另一个内存区域以访问实现所需的时间。但是，将实现与规范分开在结构上更清晰。

如果函数的实现位于类之外，我们必须指定该实现所属的类。C++ 中的作用域解析运算符用于此目的。它由类名和两个连续的冒号组成。通常，格式为

```
return_type class_name::function_name(parameters) (implementation);
```

对于我们上面讨论的 Queue 示例，我们将较短的函数 enqueue 和 dequeue 放在类中，而将较长函数的实现放在类之外，使用作用域解析运算符，即 "Queue::"，如下面的代码所示。

```
bool Queue::compact(void) { // Queue:: is the scope resolution operator
    if (front == 0) {
```

```
cout<<"Error: Queue overflow"<<endl;
return false;
}
else {
for (int i=0;i<rear-front;i++)
buffer[i]=buffer[i+front];
rear = rear - front;
front = 0;
return true;
}
}
```

对于更长的实现，如果实现非常长（例如，超过一百行），将成员函数的函数体放在类定义之外可以使结构更好。

### 3.2.3 类中的对象

与 C 中的结构体一样，C++ 中的类可以用于声明变量。由类声明的变量称为类的 **对象**。例如：

```
Queue r; // r is a variable (object) of Queue class.
Queue *s; // s is a pointer to a Queue variable.
r.enqueue(25); // push/add a number into the Queue variable
x = r.dequeue(); // pop/remove the front element from the Queue variable
s = new Queue; // create a heap object of the Queue and link it to s
s->enqueue(25); // push a number into the object pointed to by s
y = s->dequeue(); // pop the front element from the Queue object.
```

如本示例所示，我们可以从堆栈或堆中为变量（对象）分配内存。在此示例中，我们将 `r` 声明为 Queue 类的变量。该变量在编译期间从堆栈获取内存（或创建对象）。我们可以通过 `r.enqueue(int)` 操作立即将一个整数推入 `r` 对象。

另一方面，变量 `s` 不是 `Queue` 类的对象。它是指向堆中 `Queue` 对象的指针。该对象由 `new` 操作动态创建：

```
s = new Queue();
```

创建对象后，我们通过 `s->enqueue(int)` 操作将一个整数推入与 `s` 链接的对象。

### 3.2.4 构造函数和析构函数的定义

类中的 **构造函数** 是一种特殊的成员函数，其名称与类名相同。构造函数用于在创建对象时自动初始化对象。我们还可以定义具有不同参数个数或不同参数类型的多个构造函数。定义两个或多个同名函数称为 **重载**。只要这些函数具有不同的参数列表，编译器就会将它们视为不同的函数。

**析构函数** 是一种特殊的成员函数，其名称与类名相同，但前面加有波浪字符 "~"。波浪字符常用于取补运算，暗示析构函数是构造函数的补运算。析构函数用于删除对象（回收

