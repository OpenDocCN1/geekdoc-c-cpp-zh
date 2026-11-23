

每加仑，但此值由单独的方法返回，专门为了让子类能够重写它。此处展示了这样的子类：

![](img/54b594caaf7430c479dc1b5dd490a4e6_286_0.png)

```
class EfficientCarMilesEstimator : public MilesEstimator
{
   private:
      virtual int getMilesPerGallon() { return 35; }
};
```

Code snippet from MilesEstimator\EfficientCarMilesEstimator.b

通过重写这一个私有方法，新类完全改变了现有未修改公共方法的行为。超类中的 getMilesLeft() 方法将自动调用私有 getMilesPerGallon() 方法的重写版本。使用新类的示例如下：

![](img/54b594caaf7430c479dc1b5dd490a4e6_286_1.png)

```
EfficientCarMilesEstimator myEstimator;
myEstimator.setGallonsLeft(2);
cout << "I can go " << myEstimator.getMilesLeft() << " more miles." << endl;
```

Code snippet from MilesEstimator\TestMilesEstimator.cpp

这一次，输出反映了重写后的功能：

我还能行驶 70 英里。

> 重写私有方法和受保护方法是改变类某些特性而无需大规模重构的好方法。

## 超类方法具有默认参数

子类和超类可以各自拥有不同的默认参数，但所使用的参数取决于变量的声明类型，而非底层对象。以下是一个子类在重写方法中提供不同默认参数的简单示例：

```
class Super
{
   public:
      virtual void go(int i = 2) {
         cout << "Super's go with i= " << i << endl;
      }
};

class Sub : public Super
{
   public:
      virtual void go(int i = 7) {
         cout << "Sub's go with i= " << i << endl;
      }
};
```

如果在 Sub 对象上调用 go()，将使用默认参数 7 执行 Sub 版本的 go()。如果在 Super 对象上调用 go()，将使用默认参数 2 执行 Super 版本的 go()。然而（这就是奇怪的地方），如果在实际上指向 Sub 对象的 Super 指针或 Super 引用上调用 go()，将调用 Sub 版本的 go()，但它会使用 Super 的默认参数 2。以下示例展示了这种行为：

```
Super mySuper;
Sub mySub;
Super& mySuperReferenceToSub = mySub;
mySuper.go();
mySub.go();
mySuperReferenceToSub.go();
```

The output of this code is as follows:

```
Super's go with i=2
Sub's go with i=7
Sub's go with i=2
```

这种行为的原因是，C++ 将默认参数绑定到描述所涉对象的表达式的类型，而不是实际对象类型。出于同样的原因，C++ 中的默认参数不会被“继承”。如果上面的 Sub 类未能像其父类一样提供默认参数，那么它将用一个新的非零参数版本来重载 go() 方法。

> 重写带有默认参数的方法时，你也应该提供一个默认参数，并且最好是相同的值。建议为默认值使用符号常量，以便在子类中使用相同的符号常量。

## 超类方法具有不同的访问级别

你可能希望以两种方式更改方法的访问级别——尝试使其更严格或更不严格。这两种情况在 C++ 中都不太合理，但尝试这样做确实有少数合理的理由。

要对方法（或数据成员）实施更严格的限制，你可以采用两种方法。一种是更改整个基类的访问说明符。这种方法将在本章后面描述。另一种方法是简单地在子类中重新定义访问权限，如下面的 Shy 类所示：

```
class Gregarious
{
public:
    virtual void talk() { cout << "Gregarious says hi!" << endl; }
};
class Shy : public Gregarious
{
    protected:
    virtual void talk() { cout << "Shy reluctantly says hello." << endl; }
};
```

Shy 类中 talk() 的受保护版本正确地重写了该方法。任何尝试在 Shy 对象上调用 talk() 的客户端代码都会得到编译错误：

```
myShy.talk(); // BUG: Attempt to access protected method.
```

然而，该方法并未完全受保护。只需获得一个 Gregarious 引用或指针，即可访问你以为受保护的方法：

```
Shy myShy;
Gregarious & ref = myShy;
ref.talk();
```

前面代码的输出是：

```
Shy reluctantly says hello.
```

这证明了在子类中将方法设为受保护确实重写了该方法（因为子类版本被正确调用），但也证明了如果超类将其设为公共，则无法完全强制执行受保护的访问权限。

> 没有合理的方法（也没有充分理由）来限制对公共父类方法的访问。

在子类中放宽访问限制要容易得多（也合理得多）。最简单的方法是提供一个公共方法，该方法调用超类中的受保护方法，如下所示：

```
class Secret
{
protected:
    virtual void dontTell() { cout << "I'll never tell." << endl; }
};
class Blabber : public Secret
{
public:
    virtual void tell() { dontTell(); }
};
```

调用 Blabber 对象的公共 tell() 方法的客户端将实际访问 Secret 类的受保护方法。当然，这并未真正改变 dontTell() 的访问级别，它只是提供了一种公共访问方式。

你也可以在 Blabber 子类中显式重写 dontTell() 并赋予其带有公共访问权限的新行为。这比降低访问级别合理得多，因为通过基类引用或指针会发生什么完全清楚。例如，假设 Blabber 实际上将 dontTell() 方法设为公共：

```
class Secret
{
    protected:
        virtual void dontTell() { cout << "I'll never tell." << endl; }
};

class Blabber : public Secret
{
    public:
        virtual void dontTell() { cout << "I'll tell all!" << endl; }
};
```

如果在 Blabber 对象上调用 dontTell() 方法，它将输出 I'll tell all!

```
myBlabber.dontTell(); // Outputs "I'll tell all!"
```

然而，在这种情况下，超类中的受保护方法仍然保持受保护状态，因为任何通过指针或引用调用 Secret 的 dontTell() 方法的尝试都无法编译。

```
Blabber myBlabber;
Secret& ref = myBlabber;
Secret* ptr = &myBlabber;
ref.dontTell(); // BUG: Attempt to access protected method.
ptr->dontTell(); // BUG: Attempt to access protected method.
```

> 更改方法访问级别唯一真正有用的方法是为受保护方法提供一个限制较少的访问器。

## 子类中的拷贝构造函数和赋值运算符

第 7 章指出，当类中具有动态分配的内存时，提供拷贝构造函数和赋值运算符被视为良好的编程实践。定义子类时，需要小心处理拷贝构造函数和运算符。

如果你的子类没有任何特殊数据（通常是指针）需要非默认拷贝构造函数或运算符，那么无论超类是否有，你都不需要提供一个。如果子类省略了拷贝构造函数或运算符，将为子类中指定的数据成员提供默认拷贝构造函数或运算符，并将使用超类的拷贝构造函数或运算符来处理超类中指定的数据成员。

另一方面，如果你在子类中指定了拷贝构造函数，则需要显式链接到父类拷贝构造函数，如下面的代码所示。如果不这样做，对象的父类部分将使用默认构造函数（而不是拷贝构造函数！）。

```
class Super
{
public:
Super();
Super(const Super& inSuper);
};
class Sub : public Super
{
public:
Sub();
Sub(const Sub& inSub);
};
Sub::Sub(const Sub& inSub) : Super(inSub)
{
}
```

同样，如果子类重写了 operator=，几乎总是需要调用父类的 operator= 版本。唯一不这样做的情况是，当你出于某种奇怪的原因只想在赋值时分配对象的一部分时。以下代码展示了如何从子类调用父类的赋值运算符：

```
Sub& Sub::operator=(const Sub& inSub)
{
if (&inSub == this) {
return *this;
}
Super::operator=(inSub); // Calls parent's operator=.
// Do necessary assignments for subclass.
return *this;
}
```

> 如果子类未指定自己的拷贝构造函数或 operator=，父类功能将继续工作。如果子类确实提供了自己的拷贝构造函数或运算符，则需要显式引用父类版本。

## 关于 virtual 的真相

当你在本章前面首次遇到方法重写时，我们告诉过你只有虚方法才能被正确重写。我们之所以必须添加“正确”这个限定词，是因为如果方法不是虚方法，你仍然可以尝试重写它，但会以微妙的方式出错。

## 隐藏而非重写

以下代码展示了一个超类和一个子类，各具一个方法。子类试图重写超类中的方法，但该方法在超类中未被声明为虚方法。

