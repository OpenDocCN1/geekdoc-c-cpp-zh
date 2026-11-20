

```
class Foo : public FooSuperclass
{
public:
    Foo () : FooSuperclass( "arg" ) // sample initialization list
    {}
};
```

超类构造函数的调用应出现在初始化列表中的类字段之前。

## 多态与对象销毁

一个棘手的情况是对象的销毁，以及当通过接口销毁对象时它是如何工作的。例如，你可能有如下代码：

```
class Drawable
{
public:
    virtual void draw () = 0;
};
```

```
class MyDrawable : public Drawable
{
public:
    virtual void draw () {};
    MyDrawable () {};
    ~MyDrawable () {};

private:
    int * _my_data;
};
```

```
MyDrawable::MyDrawable ()
{
    _my_data = new int;
}
```

```
MyDrawable::~MyDrawable ()
{
    delete _my_data;
}
```

```
void deleteDrawable (Drawable *drawable)
{
    delete drawable;
}
```

```
int main ()
{
    deleteDrawable( new MyDrawable() );
}
```

那么在 deleteDrawable 内部会发生什么？请记住，使用 delete 时会调用析构函数。所以这一行

```
delete drawable;
```

正在对对象进行函数调用。但是编译器如何知道如何找到 MyDrawable 的析构函数呢？它不知道 drawable 变量的确切类型——它只知道它是一个 Drawable，即具有名为 draw 的方法的东西。它只知道如何找到与 Drawable 关联的析构函数，而不是 MyDrawable 本身的析构函数。不幸的是，由于 MyDrawable 类在其构造函数中分配内存，因此 MyDrawable 析构函数运行以释放该内存非常重要。

你可能会想——这不正是虚函数应该修复的那种问题吗？答案是——是的，正是如此！我们需要做的是在 Drawable 类中将析构函数声明为虚函数，这样当对指向 Drawable 的指针调用 delete 时，编译器就会知道要查找被重写的析构函数。

```
class Drawable
{
public:
    virtual void draw ();
    virtual ~Drawable ();
};
```

```
class MyDrawable : public Drawable
{
public:
    virtual void draw ();
    MyDrawable ();
    virtual ~MyDrawable ();

private:
    int * _my_data;
};
```

通过将超类中的析构函数设为虚函数，每当使用 delete 释放 Drawable 接口时，都会调用被重写的析构函数。

作为一般规则，每当你将超类中的任何方法设为虚函数时，都应该将超类析构函数设为虚函数。一旦你将某个方法设为虚函数，就意味着有人可以将该类传递给接受接口的方法。这些方法可以做任何它们想做的事情，包括删除对象，因此请将析构函数设为虚函数，以确保对象被正确清理。

## 切片问题

切片问题是使用继承时需要注意的另一个问题。当你有类似以下代码时，就会发生对象切片：

```
class Superclass
{
};

class Subclass : public Superclass
{
    int val;
};
```

```
int main()
{
    Subclass sub;
    Superclass super = sub;
}
```

来自 Subclass 的字段 val 不会作为赋值给 super 的一部分被复制！不幸的是，这通常不是你想要的（尽管 C++ 允许这样做），因为对象只部分存在。这种切片有时可以工作，但通常会导致崩溃。73

幸运的是，有一种方法可以让编译器告诉你这种问题。你可以将 Superclass 的拷贝构造函数声明为私有且不实现它：

```
class Superclass
{
public:
    // note that since we are declaring the copy constructor we now
    // need to provide our own default constructor
    Superclass () {}
private:
    // prohibited, we will not define this method
    Superclass (const Superclass& other);
};

class Subclass : public Superclass
{
    int val;
};

int main ()
{
    Subclass sub;
    Superclass super = sub; // now this line of code causes a compilation error
}
```

但如果你确实想要拷贝构造函数呢？避免此问题的另一种方法是，确保你创建的任何超类至少有一个纯虚函数。这样可以保证，即使你只写：

```
Superclass super;
```

代码将无法编译，因为你不能创建带有纯虚函数的对象。另一方面，你仍然可以写：

```
Superclass *super = & sub;
```

这样你就可以获得多态的好处，而没有切片问题。

## 与子类共享代码

迄今为止，我们讨论了使用 public 和 private 保护——public 方法对类外的任何人都可用，private 方法和数据仅可用于类的其他方法。

但如果你希望超类提供可以由子类调用但不能由外部类调用的方法，该怎么办？首先，你会想这样做吗？你可能会。子类共享一些实现代码是非常常见的。

例如，假设我们有一个方法，通过清除屏幕区域来帮助对象绘制自身。我们将此方法称为 clearRegion：

```
class Drawable
{
public:
    virtual void draw ();
    virtual ~Drawable ();
    void clearRegion (int x1, int y1, int x2, int y2);
};
```

在这里使用继承的目的不是继承接口，而是允许子类访问公共实现代码。这是继承的有效用法，因为子类都需要使用此方法，或者至少可能需要使用它。由于它不是类的公共接口的一部分，它只是正在创建的类层次结构的一个实现细节。

但是我们如何防止此方法成为类接口的一部分呢？如上所示，将其设为 public 允许任何人调用此方法——尽管它本不应该这样。另一方面，你不能将方法设为 private，因为子类无法访问私有字段或方法，阻止子类访问将违背整个目的！

## 受保护数据

答案是使用第三个也是最后一个访问修饰符——protected。类中 protected 部分的任何方法都可以被子类访问，与 private 方法不同，但对类外不可用，与 public 方法不同。protected 的语法与 public 和 private 相同：

```
class Drawable
{
public:
    virtual void draw ();
    virtual ~Drawable ();
protected:
    void clearRegion (int x1, int y1, int x2, int y2);
};
```

现在只有 Drawable 的子类可以访问 clearRegion。

protected 方法通常很有用，但我绝不建议使用 protected 数据。没有必要将数据的完全访问权限暴露给整个类层次结构，原因与你不想在其他任何地方暴露数据相同——你希望将来能够更改它。相反，请使用 protected 方法在子类中提供对该数据的访问。

## 类级数据

迄今为止，你使用类所能做的就是将数据存储在单个对象实例中。在许多情况下，这已经足够，但有些情况下，你确实希望能够保存特定于类整体而非特定于某个特定对象的数据。一个例子是，如果你创建了一个要求每个对象都有唯一序列号的类。每个对象都应该有自己的序列号，但你如何跟踪要分配的下一个序列号呢？你需要在类级别有一个地方来存储“下一个序列号”，这样每次构造新对象时，你就知道要给它的值。（你为什么要这样做：一方面，为每个对象使用序列号可以轻松在日志语句中识别对象。序列号可用于跟踪日志文件中多行的对象。）

创建类级数据的方法是使用类的静态成员。与普通实例数据不同，静态数据不是任何单个对象的一部分；它可用于类的所有对象，如果是 public，则可用于所有人。事实上，静态变量非常类似于全局变量，只不过要从类外部访问静态变量，你需要在变量名前加上类名作为前缀。

让我们看看它是什么样子。这是一个声明静态变量的类：

```cpp
class Node
{
public:
    static int serial_number;
};

// not inside the class declaration--so we need to use Node:: as a
// prefix
static int Node::serial_number = 0;
```

除了拥有静态变量外，你还可以拥有静态方法——即属于类但无需对象实例即可使用的方法。让我们看看如何通过添加名为 _getNextSerialNumber 的私有静态方法来为每个对象创建序列号。

```cpp
class Node
{
public:
    Node();

private:
    static int _getNextSerialNumber();

    // static, one copy for the whole class
    static int _next_serial_number;

    // non-static, available to each object, but not to static methods
    int _serial_number;
};

// not inside the class declaration--so we need to use Node:: as a
// prefix
static int Node::serial_number = 0;

Node::Node()
    : _serial_number( _getNextSerialNumber() )
{ }

int Node::_getNextSerialNumber()
```

