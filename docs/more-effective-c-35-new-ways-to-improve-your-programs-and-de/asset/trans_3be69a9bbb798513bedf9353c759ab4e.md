
这不应该编译。毕竟，pt 不是指针，它是一个对象，你不能删除对象。只有指针才能被删除，对吧？

没错。但请记住条目 5 中提到的，编译器会尽可能使用隐式类型转换来使函数调用成功，并回顾条目 8 中提到的，使用 delete 运算符会导致调用析构函数和 operator delete，它们都是函数。编译器希望这些函数调用成功，因此在上面的 delete 语句中，它们会将 pt 隐式转换为 Tuple*，然后删除它。这几乎肯定会破坏你的程序。

如果 pt 拥有它所指向的对象，那么该对象现在会被删除两次：一次是在调用 delete 时，另一次是在调用 pt 的析构函数时。如果 pt 不拥有该对象，那么其他人拥有。那个其他人可能就是删除 pt 的人，在这种情况下一切都好。然而，如果被 pt 指向的对象的所有者不是删除 pt 的人，我们可以预期合法所有者稍后会再次删除该对象。这些场景中的第一个和最后一个会导致对象被删除两次，而多次删除对象会产生未定义行为。

这个 bug 特别具有隐蔽性，因为智能指针背后的整个理念就是让它们尽可能像普通指针一样看起来和感觉。你越接近这个理想，你的客户就越可能忘记自己正在使用智能指针。如果他们这样做了，如果他们继续认为为了避免资源泄漏，只要调用了 new 就必须调用 delete，又有谁能责怪他们呢？

结论很简单：除非有充分理由，否则不要提供向普通指针的隐式转换运算符。

## 智能指针与基于继承的类型转换

![](img/cf6caacae3d358edd9446ba5c4af14fa_189_0.png)

```
class MusicProduct {
public:
    MusicProduct(const string& title);
    virtual void play() const = 0;
    virtual void displayTitle() const = 0;
    ...
};
```

```
class Cassette: public MusicProduct {
public:
    Cassette(const string& title);
    virtual void play() const;
    virtual void displayTitle() const;
    ...
};

class CD: public MusicProduct {
public:
    CD(const string& title);
    virtual void play() const;
    virtual void displayTitle() const;
    ...
};
```

再假设我们有一个函数，给定一个 MusicProduct 对象，显示产品的标题然后播放它：

```
void displayAndPlay(const MusicProduct* prmp, int numTimes)
{
    for (int i = 1; i <= numTimes; ++i) {
        prmp->displayTitle();
        prmp->play();
    }
}
```

这样的函数可能会这样使用：

```
Cassette *funMusic = new Cassette("Alapalooza");
CD *nightmareMusic = new CD("Disco Hits of the 70s");
displayAndPlay(funMusic, 10);
displayAndPlay(nightmareMusic, 0);
```

这里没有什么意外，但看看如果我们用所谓的智能对应物替换普通指针会发生什么：

```
void displayAndPlay(const std::tr1::MusicProduct& prmp,
                    int numTimes);

SmartPtr<Cassette> funMusic(new Cassette("Alapalooza"));
SmartPtr<CD> nightmareMusic(new CD("Disco Hits of the 70s"));
displayAndPlay(funMusic, 10);   // error!
displayAndPlay(nightmareMusic, 0); // error!
```

如果智能指针这么聪明，为什么它们无法编译？

它们无法编译是因为不存在从 SmartPtr<CD> 或 SmartPtr<Cassette> 到 SmartPtr<MusicProduct> 的转换。就编译器而言，这是三个独立的类——它们之间没有任何关系。编译器凭什么要认为否则呢？毕竟，SmartPtr<CD> 或 SmartPtr<Cassette> 并不继承自 SmartPtr<MusicProduct>。由于这些类之间没有继承关系，我们很难指望编译器四处将一种类型的对象转换为另一种类型的对象。

幸运的是，有一种方法可以绕过这一限制，其想法（如果不说做法）很简单：为每个智能指针类添加一个隐式类型转换运算符（参见条目 5），用于每个它应该能够隐式转换到的智能指针类。例如，在音乐层次结构中，你会向 Cassette 和 CD 的智能指针类添加一个 operator SmartPtr<MusicProduct>：

```
class SmartPtr<Cassette> {
public:
    operator SmartPtr<MusicProduct>() {
        return SmartPtr<MusicProduct>(pointee);
    }
    ...
private:
    Cassette *pointee;
};

class SmartPtr<CD> {
public:
    operator SmartPtr<MusicProduct>() {
        return SmartPtr<MusicProduct>(pointee);
    }
    ...
private:
    CD *pointee;
};
```

这种方法的缺点有两个。首先，你必须手动特化 SmartPtr 类的实例化，以便添加必要的隐式类型转换运算符，但这基本上违背了模板的初衷。其次，你可能需要添加许多这样的转换运算符，因为你所指向的对象可能位于继承层次结构的深处，你必须为该对象直接或间接继承的每个基类提供一个转换运算符。（如果你认为可以通过仅为每个直接基类提供一个隐式类型转换运算符来绕过这个问题，那就再想想。因为编译器被禁止一次使用多个用户定义的类型转换函数，除非能在一步内完成，否则它们无法将智能指针到 T 转换为智能指针到 T 的间接基类。）

如果能以某种方式让编译器为你编写所有这些隐式类型转换函数，那将是一个巨大的节省时间的方法。多亏了最近的语言扩展，你可以做到。所提及的扩展是能够声明（非虚拟）成员函数模板（通常简称为成员模板），你可以使用它来生成智能指针转换函数，如下所示：

```
template<class T>
class SmartPtr {
public:
    SmartPtr(T* realPtr = 0);
    T* operator->() const;
    T& operator*() const;
    template<class newType>
    operator SmartPtr<newType>() // implicit conversion ops.
    {
        return SmartPtr<newType>(pointee);
    }
    ...
};
```

现在稳住，这不是魔法——但也差不多。它的工作原理如下。（我稍后会给出一个具体示例，所以如果这段剩余部分读起来像天书，请不要绝望。看完示例后，它会更有意义，我保证。）假设编译器有一个智能指针到 T 的对象，并且需要将该对象转换为智能指针到 T 的基类。编译器检查 SmartPtr<T> 的类定义，看是否声明了所需的转换运算符，但并没有。（不可能：上面的模板中没有声明转换运算符。）然后编译器检查是否有一个可以实例化的成员函数模板，以便执行它所寻找的转换。它找到了这样的模板（即接受形式类型参数 newType 的那个）。因此，它用 newType 绑定到 T 的基类（即转换的目标）来实例化该模板。此时，唯一的问题是实例化的成员函数的代码是否能编译。为了能够编译，将（普通）指针 pointee 传递给智能指针到基类的构造函数必须是合法的，pointee 的类型是 T，因此将其转换为指向其（公有或保护）基类的指针当然是合法的。因此，类型转换运算符的代码将能够编译，从智能指针到 T 到智能指针到基类的隐式转换将会成功。

一个示例会有所帮助。让我们回到 CD、磁带和音乐产品的层次结构中。我们之前看到，以下代码无法编译，因为编译器无法将 CD 或磁带的智能指针转换为音乐产品的智能指针：

```
void displayAndPlay(const SmartPtr<MusicProduct>& pmp,
    int howMany) ;

SmartPtr<Cassette> funMusic(new Cassette("Alapalooza")) ;
SmartPtr<CD> nightmareMusic(new CD("Disco Hits of the 70s")) ;

displayAndPlay(funMusic, 10) ; // used to be an error
displayAndPlay(nightmareMusic, 0) ; // used to be an error
```

使用包含隐式类型转换运算符成员函数模板的修订版智能指针类后，这段代码将能够编译。要了解原因，请看这个调用：

```
displayAndPlay(funMusic, 10) ;
```

对象 funMusic 的类型是 SmartPtr<Cassette>。函数 displayAndPlay 期望一个 SmartPtr<MusicProduct> 对象。编译器检测到类型不匹配，并寻找将 funMusic 转换为 SmartPtr<MusicProduct> 对象的方法。它们在 SmartPtr<MusicProduct> 类中查找接受 SmartPtr<Cassette> 的单参数构造函数（参见条目 5），但未找到。它们在 SmartPtr<Cassette> 类中查找生成 SmartPtr<MusicProduct> 类的隐式类型转换运算符，但该查找也失败了。然后它们查找可以实例化以生成其中一个函数的成员函数模板。它们发现 SmartPtr<Cassette> 内部的模板，当用 newType 绑定到 MusicProduct 来实例化时，会生成所需的函数。它们实例化该函数，生成以下代码：

```
SmartPtr<Cassette>::operator SmartPtr<MusicProduct>()
{
    return SmartPtr<MusicProduct>(pointee) ;
}
```

这能编译吗？就所有实际目的而言，这里除了用 pointee 作为参数调用 SmartPtr<MusicProduct> 构造函数外，什么也没发生，所以真正的问题是能否用 Cassette* 指针构造一个 SmartPtr<MusicProduct> 对象。SmartPtr<MusicProduct> 构造函数期望一个 MusicProduct* 指针，但现在我们处于普通指针类型之间转换的熟悉领域，很明显 Cassette* 可以在期望 MusicProduct* 的地方传递。因此，SmartPtr<MusicProduct> 的构造成功了，SmartPtr<Cassette> 到 SmartPtr<MusicProduct> 的转换也同样成功。瞧！智能指针类型的隐式转换。还有什么比这更简单的呢？

此外，还有什么比这更强大的呢？不要被这个示例误导，以为这仅适用于继承层次结构向上的指针转换。所示方法适用于任何合法的
