

## SOLUTION

首先，让我们考虑 StringBuf。请注意，默认的成员逐个复制和赋值对 StringBuf 来说没有意义，因此这两个操作都被禁止（声明为私有且未定义）。

Optimized::StringBuf 现在承担了 Original::String 曾为你完成的部分工作。StringBuf 的默认构造和析构正如你所期望的那样：

```cpp
namespace Optimized
{
StringBuf::StringBuf()
: buf(0), len(0), used(0), refs(1) { }

StringBuf::~StringBuf() { delete[] buf; }
}
```

Reserve() 同样来自我们的 Original::String，很熟悉：

```cpp
void StringBuf::Reserve( size_t n )
{
    if( len < n )
    {
        size_t newlen = max( len * 1.5, n );
        char* newbuf = new char[ newlen ];
        copy( buf, buf+used, newbuf );

        delete[] buf; // now all the real work is
        buf = newbuf; // done, so take ownership
        len = newlen;
    }
}
```

StringBuf 就这些。

接下来，考虑 String 本身。默认构造函数很容易实现：

```cpp
String::String() : data_(new StringBuf) { }
```

在析构函数中，我们必须记住管理引用计数，因为可能有其他 String 对象共享同一个 StringBuf 表示。如果其他 String 仍在使用 StringBuf，我们就不去管它，只是在递减使用计数后离开，以表示我们不再关心它。但如果我们是 StringBuf 的最后一个客户端，我们就清理它：

```cpp
String::~String()
{
    if( --data_->refs < 1 ) // last one out ...
    {
        delete data_; // ... turns off the lights
    }
}
```

改变引用计数的唯一其他地方是在拷贝构造函数中，我们将编写它以实现懒拷贝语义，只需指向另一个 String 现有的 StringBuf 并增加计数以记录我们的存在。这是一个“浅”拷贝。只有当我们发现需要修改共享此缓冲区的字符串之一时，我们才会分离出共享表示（即进行深拷贝）。

```cpp
String::String( const String& other )
    : data_(other.data_)
{
    ++data_->refs;
}
```

我选择实现一个额外的 AboutToModify() 辅助函数以提高代码清晰度，因为除了 Append() 之外，其他修改器也会用到它。AboutToModify() 确保我们拥有内部缓冲区的非共享副本——如果尚未执行深拷贝，它会懒惰地执行深拷贝。为了方便，AboutToModify() 还接受一个最小缓冲区大小提示，这样我们就不会不必要地对整个字符串进行自己的副本，然后立即进行第二次分配以获取更多空间。

```cpp
void String::AboutToModify( size_t n )
{
    if( data_->refs > 1 )
    {
        auto_ptr<StringBuf> newdata( new StringBuf );
        newdata->Reserve( max( data_->len, n ) );
        copy( data_->buf, data_->buf+data_->used, newdata->buf );
        newdata->used = data_->used;

        --data_->refs;
        data_ = newdata.release(); // now all the real work is
    } // done, so take ownership
    else
    {
        data_->Reserve( n );
    }
}
```

既然所有其他机制都已就位，Append() 就很简单了。和以前一样，它只是声明即将修改字符串，从而确保物理字符串缓冲区既未共享又足够大以容纳一个额外字符。然后它继续进行更改：

```cpp
void String::Append( char c ) {
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}
```

就这些。在下一步中，我们将使接口稍微丰富一点，看看会发生什么。

## Item 15: Lazy Optimization, Part 3:
### ITERATORS AND REFERENCES
### DIFFICULTY: 6

在这个小系列的第三部分中，我们将研究引用和迭代器对写时复制字符串的影响。你能发现问题所在吗？

考虑来自第 14 条的写时复制 Optimized::String 类，但增加了两个新函数：Length() 和 operator[]()。

```cpp
namespace Optimized
{
    class StringBuf
    {
    public:
        StringBuf();          // start off empty
        ~StringBuf();         // delete the buffer
        void Reserve( size_t n ); // ensure len >= n

        char*   buf;          // allocated buffer
        size_t  len;          // length of buffer
        size_t  used;         // # chars actually used
        unsigned refs;        // reference count

    private:
        // No copying...
        //
        StringBuf( const StringBuf& );
        StringBuf& operator=( const StringBuf& );
    };
    class String
    {
    public:
        String();             // start off empty
        ~String();              // decrement reference count
                               // (delete buffer if refs==0)
        String( const String & ); // point to same buffer and
                               // increment reference count
        void Append( char );   // append one character
                               // append one character
        size_t Length() const; // string length

        char& operator[](size_t); // element access
        const char operator[](size_t) const;

        // ... operator=() etc. omitted ...

    private:
       void AboutToModify( size_t n );
       StringBuf* data_;    // lazy copy, ensure len==n
    };
}
```

这允许如下代码：

```cpp
if ( s.Length() > 0 )
{
   cout << s[0];
   s[0] = 'a';
}
```

实现 Optimized::String 的新成员。其他成员是否需要因为新成员函数而更改？请解释。

## SOLUTION

考虑来自第 14 条的写时复制 Optimized::String 类，但增加了两个新函数：Length() 和 operator[]()。

本条的目的是演示，为什么添加像 operator[] 这样的功能会改变 Optimized::String 的语义，以至于影响类的其他部分。但首先要解决首要问题：

实现 Optimized::String 的新成员。

Length() 函数很简单：

```cpp
namespace Optimized
{
   size_t String::Length() const
   {
      return data_->used;
   }
}
```

然而，operator[] 并不像乍看之下那么简单。在接下来的内容中，我希望你注意到，operator[] 所做的事情（非 const 版本返回指向字符串的引用）与 begin() 和 end() 对标准字符串所做的事情（它们返回“指向”字符串的迭代器）实在没有什么不同。任何 std::basic_string 的写时复制实现都会遇到我们下面讨论的相同考虑因素。

### 为可共享字符串编写 operator[]

下面是一个天真的第一次尝试：

```cpp
// BAD: Naïve attempt #1 at operator[]
//
char& String::operator[]( size_t n )
{
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}
```

这远远不够好。考虑：

```cpp
// Example 15-1: Why attempt #1 doesn't work
//
void f( const Optimized::String& s )
{
    Optimized::String s2( s ); // take a copy of the string
    s2[0] = 'x';               // oops: also modifies s!
}
```

你可能会认为，示例 15-1 的程序员对这个副作用会有点不高兴。你是对的。毕竟，他不仅在本意只修改一个字符串时却同时修改了两个字符串，而且那个不可见地被修改的字符串本应是 const！可怜的 f() 的作者因此变成了某种撒谎者，因为他最终无意中修改了他承诺会保持 const 的东西。但他并非有意撒谎，因为这里根本没有任何强制转换或其他颠覆/扭曲行为。事情尽管如此还是出了严重问题，这可不是什么好景象，除非是少数也喜欢看车祸的奇怪人士。

那么，让我们回到 String::operator[]() 再试一次。至少，我们最好确保字符串不是共享的，否则调用者可能会无意中修改在他看来是两个无关 String 的东西。“啊哈，”曾经天真的程序员想，“我会调用 AboutToModify() 来确保我使用的是非共享表示。”于是他做了如下事情：

```cpp
// BAD: Inadequate attempt #2 at operator[]
//
char& String::operator[]( size_t n )
{
    AboutToModify( data_->len );
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{   // no need to check sharing status this time
    return data_->buf[n];
}
```

这看起来不错，但仍然不够。问题是，我们只需稍微重新排列示例 15-1 中的问题代码，就又回到了之前的情况：

```cpp
// Example 15-2: Why attempt #2 doesn't work either
//
void f( Optimized::String& s )
{
    char& rc = s[0];   // take a reference to the first char
    Optimized::String s2( s );   // take a copy of the string
    rc = 'x';   // oops: also modifies s2!
}
```

你可能会认为，示例 15-2 的可怜程序员对这个惊喜也会有点不安。你又是对的，但就撰写本文时而言，某些流行的 basic_string 实现恰恰存在这个写时复制相关的 bug。

问题在于，引用是在原始字符串未共享时获取的，但随后字符串变成了共享状态，通过引用的单次更新修改了两个 String 对象的可见状态。

### 关键概念：不可共享的字符串

当调用非 const operator[]() 时，除了获取 StringBuf 的非共享副本外，我们还需要将字符串标记为“不可共享”，以防用户记住了引用（并稍后尝试使用它）。

现在，将字符串标记为“永久不可共享”会起作用，但这实际上有点过分。事实证明，我们真正需要做的只是将字符串标记为“暂时不可共享。”要了解我的意思，请考虑，引用已经是

