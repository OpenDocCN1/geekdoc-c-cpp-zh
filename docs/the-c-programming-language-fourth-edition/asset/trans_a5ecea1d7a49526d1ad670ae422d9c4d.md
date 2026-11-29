
为 stream_iterator 提供的运算符与其他迭代器适配器的相同（§33.2.2）：

## 流迭代器操作（§iso.24.6）

```
istream_iterator p {st};
```

输入流 st 的迭代器

```
istream_iterator p {p2};
```

复制构造函数：p 是 istream_iterator p2 的副本

```
ostream_iterator p {st};
```

输出流 st 的迭代器

```
ostream_iterator p {p2};
```

复制构造函数：p 是 ostream_iterator p2 的副本

```
ostream_iterator p {st,s};
```

输出流 st 的迭代器；使用 C 风格字符串 s 作为输出元素之间的分隔符

```
p=p2
```

p 是 p2 的副本

```
p2=++p
```

p 和 p2 指向下一个元素

```
p2=p++
```

p2=p，++p

```
*p=x
```

在 p 之前插入 x

```
*p++=x
```

在 p 之前插入 x，然后递增 p

除构造函数外，这些操作通常由通用算法（如 copy()）使用，而不是直接使用。

## 第 38 章

### 38.6 缓冲

从概念上讲，输出流将字符放入缓冲区。稍后，这些字符会被写入（“刷新到”）它们应当去的地方。这样的缓冲区称为**流缓冲区（streambuf）**。其定义见 <streambuf>。不同类型的流缓冲区实现不同的缓冲策略。通常，流缓冲区将字符存储在数组中，直到溢出迫使其将字符写入真正的目的地。因此，ostream 可以图形化表示如下：

```
ostream:
real destination

tellp()
begin

streambuf:
current
end

locale:
character buffer
```

**输出流（ostream）** 及其 **流缓冲区（streambuf）** 的模板实参集合必须相同，并且它们决定字符缓冲区中使用的字符类型。

**输入流（istream）** 类似，只是字符流的方向相反。

无缓冲 I/O 就是**流缓冲区（streambuf）**立即传输每个字符，而不是保留字符直到收集到足够多以便高效传输的 I/O。

缓冲机制中的关键类是**基础流缓冲区（basic_streambuf）**：

```
template<typename C, typename Tr = char_traits<C>>
class basic_streambuf {
public:
    using char_type = C;
    // the type of a character
    using int_type = typename Tr::int_type;
    // the integer type to which
    // a character can be converted
    using pos_type = typename Tr::pos_type;
    // type of position in buffer
    using off_type = typename Tr::off_type;
    // type of offset from position in buffer
    using traits_type = Tr;
    // ...
    virtual ~basic_streambuf();
};
```

通常，为（据称）最常见的情况提供了几个别名：

```
using streambuf = basic_streambuf<char>;
using wstreambuf = basic_streambuf<wchar_t>;
```

basic_streambuf 有许多操作。许多 public 操作只是调用一个 protected 虚函数，该函数确保派生类中的函数为特定类型的缓冲区适当地实现了该操作：

### public basic_streambuf<C,Tr> 操作（§iso.27.6.3）

```
sb.~basic_streambuf()
```

析构函数：释放所有资源；virtual

```
loc=sb.getloc()
```

loc 是 sb 的 locale

```
loc2=sb.pubimbue(loc)
sb.imbue(loc);
```

loc2 是指向先前 locale 的指针

```
psb=sb.pubsetbuf(s,n)
psb=sb.setbuf(s,n)
```

```
pos=sb.pubseekoff(n,w,m)
pos=sb.seekoff(n,w,m)
```

```
pos=sb.pubseekoff(n,w)
pos=sb.seekoff(n,w)
```

```
pos=sb.pubseekpos(n,m)
pos=sb.seekpos(n,m)
```

```
pos=sb.pubseekpos(n)
pos=sb.seekpos(n,ios_base::in|ios_base::out)
```

```
sb.pubsync()
sb.sync()
```

所有构造函数都是 protected 的，因为 basic_streambuf 被设计为基类。

### protected basic_streambuf<C,Tr> 操作（§iso.27.6.3）

```
basic_streambuf sb {};
```

使用无字符缓冲区和全局 locale 构造 sb

```
basic_streambuf sb {sb2};
```

sb 是 sb2 的副本（它们共享一个字符缓冲区）

```
sb=sb2
```

sb 是 sb2 的副本（它们共享一个字符缓冲区）；sb 的旧资源被释放

```
sb.swap(sb2)
```

交换 sb 和 sb2 的状态

```
sb.imbue(loc)
```

loc 成为 sb 的 locale；virtual

```
psb=sb.setbuf(s,n)
```

设置 sb 的缓冲区；psb=&sb；s 是 const char*，n 是 streamsize；virtual

```
pos=sb.seekoff(n,w,m)
```

以偏移量 n、方向 w 和模式 m 定位；pos 是结果位置或 pos_type(off_type(-1))，表示错误；virtual

```
pos=sb.seekoff(n,w)
```

pos=sb.seekoff(n,way,ios_base::in|ios_base::out)

```
pos=sb.seekpos(n,m)
```

定位到位置 n 和模式 m；pos 是结果位置或 pos_type(off_type(-1))，表示错误；virtual

```
n=sb.sync()
```

将字符缓冲区与真正的目的地或来源同步；virtual

虚函数的确切含义由派生类确定。

流缓冲区有一个 put 区域，<< 和其他输出操作向其中写入（§38.4.2），还有一个 get 区域，>> 和其他输入操作从中读取（§38.4.1）。每个区域由起始指针、当前指针和尾后指针描述：

- pbase()
- pptr()
- epptr()
- eback()
- gptr()
- egptr()

溢出由虚函数 overflow()、underflow() 和 uflow() 处理。

关于定位的用法，见 §38.6.1。

put-and-get 接口分为 public 和 protected 两种：

### public Put 和 Get basic_streambuf<C,Tr> 操作（§iso.27.6.3）（续）

```
n=sb.in_avail()
```

如果存在可读位置，n=sb.egptr()-sb.gptr()；否则返回 sb.showmanyc()

```
c=sb.snextc()
```

增加 sb 的 get 指针，然后 c=*sb.gptr()

```
n=sb.sbumpc()
```

增加 sb 的 get 指针

```
c=sb.sgetc()
```

如果没有剩余字符可获取，c=sb.underflow()；否则 c=*sb.gptr()

```
n=sb.sgetn(p,n)
```

n=sb.xsgetn(p,n)；p 是 char*

```
n=sb.sputbackc(c)
```

将 c 放回 get 区域并减小 gptr；如果放回成功，n=Tr::to_int_type(*sb.gptr())；否则 n=sb.pbackfail(Tr::to_int_type(c))

```
n=sb.sungetc()
```

减小 get 指针；如果取消获取成功，n=Tr::to_int_type(*sb.gptr())；否则 n=sb.pbackfail(Tr::to_int_type())

```
n=sb.sputc(c)
```

如果没有剩余字符可放入，n=sb.overflow(Tr::to_int_type(c))；否则 *sb.pptr()=c；n=Tr::to_int_type(c)

```
n=sb.sputn(s,n)
```

n=sb.xsputn(s,n)；s 是 const char*

protected 接口提供简单、高效且通常内联的函数来操作 put 和 get 指针。此外，还有一些需要由派生类重写的虚函数。

### protected Put 和 Get basic_streambuf<C,Tr> 操作（续）（§iso.27.6.3）

```
sb.setg(b,n,e)
```

get 区域是 [b, e)；当前 get 指针是 n

```
pc=sb.eback()
```

[pc, sb.egptr()) 是 get 区域

```
pc=sb.gptr()
```

pc 是 get 指针

```
pc=sb.egptr()
```

[sb.eback(), pc) 是 get 区域

```
sb.gbump(n)
```

增加 sb 的 get 指针

```
n=sb.showmanyc()
```

“显示有多少字符”；n 是在不调用 sb.underflow() 的情况下可读取的字符数的估计值，或者 n==-1 表示没有字符可供读取；virtual

```
n=sb.underflow()
```

get 区域中没有更多字符；补充 get 区域；n=Tr::to_int_type(c)，其中 c 是新的当前 get 字符；virtual

```
n=sb.uflow()
```

类似 sb.underflow()，但在读取新的当前 get 字符后推进 get 指针；virtual

```
n=sb.pbackfail(c)
```

放回操作失败；如果重写的 pbackfail() 无法放回，n=Tr::eof()；virtual

```
n=sb.pbackfail()
```

n=sb.pbackfail(Tr::eof())

### protected Put 和 Get basic_streambuf<C,Tr> 操作（续）（§iso.27.6.3）

```
sb.setp(b,e)
```

put 区域是 [b, e)；当前 put 指针是 b

```
pc=sb.pbase()
```

[pc, sb.epptr()) 是 put 区域

```
pc=sb.pptr()
```

pc 是 put 指针

```
pc=sb.epptr()
```

[sb.pbase(), pc) 是 put 区域

```
sb.pbump(n)
```

将 n 加到 put 指针上

```
n2=sb.xsgetn(s,n)
```

s 是 char*；对 [s, s+n) 中的每个 p 执行 sb.sgetc(*p)；n2 是读取的字符数；virtual

```
n2=sb.xsputn(s,n)
```

s 是 const char*；对 [s, s+n) 中的每个 p 执行 sb.sputc(*p)；n2 是写入的字符数；virtual

```
n=sb.overflow(c)
```

补充 put 区域，然后 n=sb.sputc(c)；virtual

```
n=sb.overflow()
```

n=sb.overflow(Tr::eof())

showmanyc()（“显示有多少字符”）函数是一个奇特的函数，旨在让用户了解机器输入系统的某些状态。它返回一个估计值，表示很快可以读取多少字符，例如通过清空操作系统的缓冲区而不是等待磁盘读取。如果无法保证在不遇到文件结束的情况下可以读取任何字符，调用 showmanyc() 返回 -1。
