
指针类型之间的隐式转换。如果你有一个笨指针类型 T1* 和另一个笨指针类型 T2*，当且仅当你可以将 T1* 隐式转换为 T2* 时，才能将智能指针-to-T1 隐式转换为智能指针-to-T2。

这种技术几乎能给你想要的行为——差不多。假设我们用一个新类 CasSingle 扩展 MusicProduct 层次结构，用于表示磁带单曲。修订后的层次结构如下：

![](img/cf6caacae3d358edd9446ba5c4af14fa_194_0.png)

现在考虑这段代码：

```
template<class T>       // as above, including member template
class SmartPtr { ... }; // for conversion operators

void displayAndPlay(const SmartPtr<MusicProduct>& pmp,
                    int howMany);

void displayAndPlay(const SmartPtr<CasSingle>& pc,
                    int howMany);

SmartPtr<CasSingle> dumbMusic(new CasSingle("Achy Breaky Heart"));
displayAndPlay(dumbMusic, 1); // error!
```

在这个示例中，displayAndPlay 被重载，一个函数接受 SmartPtr<MusicProduct> 对象，另一个接受 SmartPtr<CasSingle> 对象。当我们用 SmartPtr<CasSingle> 调用 displayAndPlay 时，我们期望选择 SmartPtr<CasSingle> 函数，因为 CasSingle 直接继承自 Cassette，只间接继承自 MusicProduct。当然，使用笨指针时情况正是如此。可惜，我们的智能指针并不那么聪明。它们使用成员函数作为转换运算符，就 C++ 编译器而言，所有对转换函数的调用都同样好。因此，对 displayAndPlay 的调用是歧义的，因为从 SmartPtr<CasSingle> 到 SmartPtr<Cassette> 的转换并不比转换到 SmartPtr<MusicProduct> 更好。

通过成员模板实现智能指针转换还有两个额外缺点。首先，对成员模板的支持很少，因此这种技术目前远非可移植。将来会改变，但没人知道要过多久。其次，其工作原理远非显而易见，因为它依赖于对函数调用的实参匹配规则、隐式类型转换函数、模板函数的隐式实例化以及成员函数模板存在的详细理解。可怜那些从未见过此技巧却被要求维护或增强依赖它的代码的程序员吧。这种技术确实巧妙，但过分的巧妙可能是危险的。

让我们别绕弯子了。我们真正想知道的是如何让智能指针类在基于继承的类型转换方面表现得就像笨指针一样。答案很简单：做不到。正如 Daniel Edelson 所指出的，智能指针很聪明，但它们不是指针。我们能做的最好办法是使用成员模板生成转换函数，然后在出现歧义的情况下使用强制类型转换（参见 Item 2）。这并非完美的状态，但相当不错，为在少数情况下不得不强制消除歧义而付出的代价，相对于智能指针能提供的复杂功能来说，微不足道。

## 智能指针与 const

回顾一下，对于笨指针，const 可以指向所指对象、指针本身，或两者兼有：

```
CD goodCD("Flood");

const CD *p;        // p is a non-const pointer
                    // to a const CD object

CD * const p = &goodCD;   // p is a const pointer to
                          // a non-const CD object;
                          // because p is const, it
                          // must be initialized

const CD * const p = &goodCD; // p is a const pointer to
                              // a const CD object
```

当然，我们希望智能指针也有同样的灵活性。不幸的是，只有一个位置可以放置 const，而且它作用于指针，而非所指对象：

```
const SmartPtr<CD> p = &goodCD;   // p is a const smart ptr
                                    // to a non-const CD object
```

这似乎很容易补救——只需创建一个指向 `const` CD 的智能指针：

```
SmartPtr<const CD> p = &goodCD;       // p is a non-const smart ptr
                                     // to a const CD object
```

现在我们可以创建所需的 const 和非 const 对象及指针的四种组合：

```
SmartPtr<CD> p;                 // non-const object,
                                // non-const pointer

SmartPtr<const CD> p;           // const object,
                                // non-const pointer

const SmartPtr<CD> p = &goodCD; // non-const object,
                                // const pointer

const SmartPtr<const CD> p = &goodCD; // const object,
                                      // const pointer,
                                      // const pointer
```

可惜，这桶蜜里有苍蝇。使用笨指针时，我们可以用非 const 指针初始化 const 指针，也可以用指向非 const 的指针初始化指向 const 对象的指针；赋值规则类似。例如：

```
CD *pCD = new CD("Famous Movie Themes");
const CD *pConstCD = pCD;       // fine
```

但如果我们用智能指针尝试同样的操作，会发生什么呢？

```
SmartPtr<CD> pCD = new CD("Famous Movie Themes");
SmartPtr<const CD> pConstCD = pCD; // fine?
```

SmartPtr<CD> 和 SmartPtr<const CD> 是完全不同的类型。就编译器所知，它们互不相关，因此没有理由认为它们赋值兼容。如今这大概是个老掉牙的故事了，唯一让这两种类型被视为赋值兼容的办法，是你提供了一个将 SmartPtr<CD> 类型对象转换为 SmartPtr<const CD> 类型对象的函数。如果你拥有支持成员模板的编译器，可以使用上面展示的技术自动生成所需的隐式类型转换运算符。（我之前说过，只要笨指针对应的转换可行，该技术就有效，我没开玩笑。涉及 const 的转换也不例外。）如果你没有这样的编译器，就得多费一番周折。

涉及 const 的转换是单行道：从非 const 到 const 是安全的，但从 const 到非 const 则不安全。此外，你用 const 指针能做的事，用非 const 指针也能做，但用非 const 指针还能做其他事（例如赋值）。同样，你用指向 const 的指针能做的事，用指向非 const 的指针也是合法的，但用指向非 const 的指针能做一些事（例如赋值），而用指向 const 的指针却做不到。

这些规则听起来像公有继承的规则。你可以从派生类对象转换为基类对象，但反过来不行，而且你对派生类对象能做的事，对基类对象也能做，但通常你还能对派生类对象做更多事。我们可以利用这种相似性来实现智能指针，让每个指向 T 的智能指针类公有继承自相应的指向 const T 的智能指针类：

![](img/cf6caacae3d358edd9446ba5c4af14fa_197_0.png)

```
template<class T>       // smart pointers to const
class SmartPtrToConst { // objects
  ...                   // the usual smart pointer
                        // member functions
protected:
  union {
    const T* constPointee; // for SmartPtrToConst access
    T* pointee; // for SmartPtr access
  };
};

template<class T>       // smart pointers to
class SmartPtr:         // non-const objects
public SmartPtrToConst<T> {
  ...                   // no data members
};
```

采用这种设计，指向非 const T 的智能指针对象需要包含一个指向非 const T 的笨指针，而指向 const T 的智能指针需要包含一个指向 const T 的笨指针。处理这种情况的天真的做法是在基类中放置一个指向 const T 的笨指针
