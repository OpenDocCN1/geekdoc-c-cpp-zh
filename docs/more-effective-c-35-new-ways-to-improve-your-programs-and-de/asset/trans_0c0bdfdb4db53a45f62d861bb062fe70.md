
用C++可以做各种各样的事情。这本书可能会让你感到畏惧，也可能会让你眼花缭乱，但读完之后，你再也不会以同样的眼光看待C++了。

如果你与C++库的设计和实现有任何关系，那么忽略
*设计与编写可重用的C++*，马丁·D·卡罗尔和玛格丽特·A·埃利斯 著，艾迪生-韦斯利，1995年。ISBN 0-201-51284-X。
将是不明智的。

卡罗尔和埃利斯讨论了库设计与实现的许多实际方面，而这些方面恰恰是其他人所忽视的。优秀的库应该小巧、快速、可扩展、易于升级、在模板实例化时优雅、功能强大且健壮。不可能针对每一项属性都进行优化，因此必须在某些方面改进库的同时牺牲其他方面，从而进行权衡。*设计与编写可重用的C++* 审视了这些权衡，并就如何进行权衡提供了切实可行的建议。

无论你是否为科学和工程应用编写软件，都值得自己看看
*科学与工程C++*，约翰·J·巴顿和李·R·纳克曼 著，艾迪生-韦斯利，1994年。ISBN 0-201-53393-6。

本书的第一部分为FORTRAN程序员讲解C++（这可不是一件令人羡慕的任务），但后半部分涵盖了几乎在任何领域都适用的技术。书中关于模板的详尽材料堪称革命性；这可能是目前可获得的最先进的材料，而且我怀疑，当你见过这些作者用模板创造的奇迹后，你就再也不会把模板仅仅视为加强版的宏了。

最后，面向对象软件开发中新兴的模式学科（参见第123页）在
*设计模式：可复用面向对象软件的基础*，埃里希·伽马、理查德·赫尔姆、拉尔夫·约翰逊和约翰·弗利西德斯 著，艾迪生-韦斯利，1995年。ISBN 0-201-63361-2。中描述。

本书概述了模式背后的理念，但其主要贡献是一份包含23种基本模式的目录，这些模式在许多应用领域都很有用。浏览这些页面，几乎肯定会发现某个你过去不得不自己发明的模式，而当你找到它时，几乎可以肯定会发现书中的设计优于你自己想出的临时方案。这里的模式名称已经成为面向对象设计新兴词汇的一部分；不了解这些名称可能很快就会妨碍你与同事沟通。本书的一个特别优势是，它强调以一种能够优雅容纳未来演变的方式设计和实现软件（参见条目32和33）。

## 推荐阅读

《设计模式》也有CD-ROM版本：
设计模式CD：可复用面向对象软件的基础。埃里希·伽马、理查德·赫尔姆、拉尔夫·约翰逊和约翰·弗利西德斯 著。艾迪生-韦斯利，1998年。ISBN 0-201-63498-8。

## 杂志

对于硬核C++程序员来说，这个城里实际上只有一家：
C++ Report，SIGS Publications，纽约，纽约。

该杂志有意决定摆脱其“仅限C++”的根源，但对领域和系统特定编程问题的更多报道本身就很有价值，而关于C++的材料，即使偶尔有点深奥，仍然是目前最好的资料。

如果你更习惯使用C而非C++，或者觉得C++ Report的材料过于极端而无用，你可能会发现这本杂志的文章更符合你的口味：
C/C++ Users Journal，Miller Freeman, Inc.，堪萨斯州，劳伦斯。

正如其名称所示，这本杂志同时涵盖C和C++。其中关于C++的文章往往假设读者的背景比C++ Report中的文章要薄弱。此外，编辑部对作者的控制比Report更严，因此杂志中的材料往往相对主流。这有助于过滤掉极端边缘的想法，但也限制了你接触真正前沿技术的机会。

† 截至2008年1月，这两本杂志均已停刊。目前没有广泛发行的专门针对C++的纸质出版物。

## Usenet新闻组

有三个Usenet新闻组专门讨论C++。通用的随意发言新闻组是comp.lang.c++。那里的帖子内容从对高级编程技术的详细解释，到热爱或憎恨C++者的牢骚和抱怨，再到全世界本科生为他们拖延到太晚才去做的作业寻求帮助，应有尽有。该新闻组的帖子量极大。除非你手头有大量空闲时间，否则你会想要使用一个过滤器来帮助区分精华与糟粕。找一个好的过滤器——糟粕多得很。

1995年11月，创建了comp.lang.c++的受管理版本。名为comp.lang.c++.moderated的新闻组也旨在进行C++及相关问题的一般讨论，但管理员的目标是剔除特定于实现的问题和评论、涵盖在详尽在线FAQ（“常见问题解答”列表）中的问题、吵架和其他大多数C++从业者不太感兴趣的事情。

一个更专注的新闻组是comp.std.c++，专门讨论C++标准本身。这个群体中“语言律师”众多，但如果你关于C++的刁钻问题在其他可用参考资料中得不到解答，这里是个不错的去处。该新闻组受管理，因此信噪比相当高；你在这里看不到任何寻求作业帮助的恳求。

## auto_ptr的实现

条目9、10、26、31和32证明了auto_ptr模板的非凡实用性。不幸的是，目前很少有编译器随附“正确”的实现。条目9和28勾勒出你如何自己编写一个的思路，但在着手实际项目时，拥有比草图更多的内容总是件好事。

下面是auto_ptr实现的两种呈现方式。第一种呈现方式记录了类接口，并在类定义之外实现所有成员函数。第二种在类定义内部实现每个成员函数。从风格上看，第二种呈现方式不如第一种，因为它未能将类接口与其实现分开。然而，auto_ptr产生简单的类，第二种呈现方式比第一种更清晰地体现了这一点。

以下是带有文档化接口的auto_ptr：

```
template<class T>
class auto_ptr {
public:
    explicit auto_ptr(T *p = 0); // see Item 5 for a
    // description of "explicit"

    template<class U>
    auto_ptr(auto_ptr<T>& rhs); // copy constructor (member
    // template (see Item 28):
    // initialize a new auto_ptr
    // with any compatible
    // auto_ptr

    ~auto_ptr();

    template<class U>
    auto_ptr& operator=(auto_ptr<U>& rhs); // assignment operator
    // member template (see
    // Item 28): assign from any
    // compatible auto_ptr
};
```

这主要是因为auto_ptr的规范多年来一直是一个移动目标。最终规范直到1997年11月才被采纳。有关详细信息，请参阅本书WWW站点上的auto_ptr信息（参见第8页）。请注意，此处描述的auto_ptr省略了官方版本中存在的一些细节，例如auto_ptr位于std命名空间中（参见条目35）以及其成员函数承诺不抛出异常。

## auto_ptr的实现

```
T& operator*() const;       // see Item 28
T* operator->() const;      // see Item 28
T* get() const;             // return value of current
                             // dumb pointer
T* release();               // relinquish ownership of
                             // current dumb pointer and
                             // return its value
void reset(T* p = 0);       // delete owned pointer;
                             // assume ownership of p
private:
  T* pointee;
  template<class U>
  friend class auto_ptr<U>;   // friends of one another
};

template<class T>
inline auto_ptr<T>::auto_ptr(T* p)
  : pointee(p)
{ }

template<class T>
template<class U>
inline auto_ptr<T>::auto_ptr(auto_ptr<U>& rhs)
  : pointee(rhs.release())
{ }

template<class T>
inline auto_ptr<T>::~auto_ptr()
{ delete pointee; }

template<class T>
template<class U>
inline auto_ptr<T>& auto_ptr<T>::operator=(auto_ptr<U>& rhs)
{
  if (this != &rhs) reset(rhs.release());
  return *this;
}

template<class T>
inline T& auto_ptr<T>::operator*() const
{ return *pointee; }

template<class T>
inline T* auto_ptr<T>::operator->() const
{ return pointee; }

template<class T>
inline T* auto_ptr<T>::get() const
{ return pointee; }
