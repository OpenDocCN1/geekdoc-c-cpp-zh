
```
void f()  // low-level, old-style line read
{
  char word[MAX_WORD][MAX_LINE];   // MAX_WORD arrays of MAX_LINE char each
  int i = 0;
  while(cin.getline(word[i++],MAX_LINE,'\n') && i<MAX_WORD)
    /* do nothing */;
}
```

对于这些函数，是什么终止了读取并不一目了然：

- 我们找到了终止符。
- 我们读取了最大数量的字符。
- 我们遇到了文件结束。
- 发生了非格式输入错误。

最后两种情况通过查看文件状态（§38.3）来处理。通常，这些情况下应采取的操作相当不同。

`read(p,n)` 在读取字符后不会向数组写入 `0`。显然，格式化输入运算符比无格式输入运算符更易使用且更不易出错。

以下函数依赖于流缓冲区（§38.6）与真实数据源之间的详细交互，只有在必要时才应使用，并且使用时必须非常小心：

**无格式输入（§iso.27.7.2.3）**

|  |  |
|---|---|
| `x=in.peek()` | `x` 是当前输入字符；`x` 不会从 `in` 的流缓冲区中提取，并且将是下一个被读取的字符 |
| `n=in.readsome(p,n)` | 如果 `rdbuf()->in.avail()==-1`，调用 `setstate(eofbit)`；否则读取 `min(n, rdbuf()->in.avail())` 个字符到 `p` 中……；`n` 是读取的字符数 |
| `x=in.sync()` | 同步缓冲区：`in.rdbuf()->pubsync()` |
| `pos=in.tellg()` | `pos` 是 `in` 的获取指针位置 |
| `in.seekg(pos)` | 将 `in` 的获取指针置于位置 `pos` |
| `in.seekg(off,dir)` | 将 `in` 的获取指针置于方向 `dir` 上的偏移 `off` 处 |

## 38.4.2 输出操作

输出操作由 `ostream`（§38.6.1）提供，除写出 `string` 的操作外，这些操作位于 `<ostream>` 中；写出 `string` 的操作位于 `<ostrstream>` 中。

```
template<typename C, typename Tr=char_traits<C>>
class basic_ostream : virtual public basic_ios<C,Tr> {
public:
  using char_type = C;
  using int_type = typename Tr::int_type;
  using pos_type = typename Tr::pos_type;
  using off_type = typename Tr::off_type;
  using traits_type = Tr;

  explicit basic_ostream(basic_streambuf<char_type,Tr>* =
nullptr);
  virtual ~basic_ostream(); // release all resources

  class sentry; // see §38.4.1
  // ...
protected:
  // move but not copy:
  basic_ostream(const basic_ostream& rhs) = delete;
  basic_ostream(basic_ostream& rhs);
  basic_ostream& operator=(basic_ostream& rhs) = delete;
  basic_ostream& operator=(const basic_ostream& rhs);
  // ...
}
```

**ostream** 提供格式化输出、无格式输出（字符输出），以及对其 **streambuf**（§38.6）的简单操作：

|  |  |
|---|---|
| **out<<x** | 根据 **x** 的类型将 **x** 写入 **out**；**x** 可以是算术类型、指针、**basic_string**、**bitset**、**complex**、**valarray**，或用户已为其定义了合适的 **operator<<()** 的任何类型 |
| **out.put(c)** | 将字符 **c** 写入 **out** |
| **out.write(p,n)** | 将字符 **[p, p+n)** 写入 **out** |
| **out.flush()** | 将字符缓冲区清空到目标 |
| **pos=out.tellp()** | **pos** 是 **out** 的放置指针位置 |
| **out.seekp(pos)** | 将 **out** 的放置指针置于位置 **pos** |
| **out.seekp(off,dir)** | 将 **out** 的放置指针置于方向 **dir** 上的偏移 **off** 处 |

除非另有说明，**ostream** 操作返回对其 **ostream** 的引用，以便我们可以“链式”操作。例如：

```
    cout << "The value of x is " << x << "\n";
```

注意，**char** 值作为字符输出，而不是作为小整数输出。例如：

```
    void print_val(char ch)
    {
        cout << "The value of '" << ch << "' is " << int(ch) << "\n";
    }
    void test()
    {
        print_val('a');
        print_val('A');
    }
```

这会打印：

```
the value of 'a' is 97
the value of 'A' is 65
```

为用户定义类型提供的 operator << 版本通常很容易编写：

```
template<typename T>
struct Named_val {
string name;
T value;
};
```

```
ostream& operator<<(ostream& os, const Named_val& nv)
{
return os << "(" << nv.name << ":" << nv.value << ")";
}
```

对于每个 Named_val<X>（其中 X 定义了 <<）这都有效。为了完全通用，必须为 basic_string<C,T> 定义 <<。

### 38.4.2.1 虚输出函数

ostream 的成员不是虚函数。程序员可以添加的输出操作不是成员，因此它们也不能是虚函数。这样做的一个原因是为了让简单操作（例如将一个字符放入缓冲区）获得接近最优的性能。运行时效率在这里通常至关重要，因此内联是必须的。虚函数仅用于为处理缓冲区溢出和下溢的操作提供灵活性（§38.6）。

然而，程序员有时希望输出一个只知道其基类的对象。由于确切类型未知，仅通过为每个新类型定义一个 << 无法实现正确的输出。相反，可以在抽象基类中提供一个虚输出函数：

```
class My_base {
public:
// ...
virtual ostream& put(ostream& s) const = 0; // write *this to s
};
```

```
ostream& operator<<(ostream& s, const My_base& r)
{
return r.put(s); // use the right put()
}
```

也就是说，put() 是一个虚函数，它确保在 << 中使用正确的输出操作。有了这一点，我们可以编写：

```
class Sometype : public My_base {
public:
// ...
ostream& put(ostream& s) const override; // the real output function
};
```

```
void f(const My_base& r, Sometype& s) // use << which calls the right put()
{
cout << r << s;
}
```

这将虚函数 `put()` 集成到由 `ostream` 和 `<<` 提供的框架中。这种技术通常可用于提供行为类似虚函数的操作，但运行时选择基于它们的第二个实参。这类似于一种以 *双重分派* 之名常用于根据两个动态类型选择操作的技术（§22.3.1）。类似的技术可用于使输入操作成为 `virtual`（§22.2.4）。

## 38.4.3 操纵器

如果将函数指针作为 `<<` 的第二个实参给出，则会调用该指针所指向的函数。例如，`cout<<cp` 表示 `pf(cout)`。这样的函数称为 *操纵器*。接受实参的操纵器可能很有用。例如：

```
cout << setprecision(4) << angle;
```

这会以四位数字打印浮点变量 `angle` 的值。

为此，`setprecision` 返回一个由 `4` 初始化的对象，并在被调用时调用 `cout.precision(4)`。这样的操纵器是一个函数对象，它由 `<<` 而不是由 `()` 调用。该函数对象的确切类型由实现定义，但它可能像这样定义：

```
struct smanip {
    ios_base& (*&)(ios_base&,int);    // function to be called
    int i;                              // value to be used
    smanip(ios_base& (*f)(ios_base&,int), int ii) :f(f), i(ii) { }
};

template<typename C, typename Tr>
  basic_ostream<C,Tr>& operator<< (basic_ostream<C,Tr>& os, const smanip& m)
  {
    m.f(os,m.i);    // call m's f with m's stored value
    return os;
  }
```

我们现在可以像这样定义 `setprecision(i)`：

```
inline smanip setprecision(int n)
  {
    auto h = [] (ios_base& s, int x) -> ios_base& { s.precision(x); return s; };
    return smanip(h,n);    // make the function object
  }
```

需要为 lambda 显式指定返回类型才能返回引用。用户不能复制 `ios_base`。

我们现在可以编写：

```
cout << setprecision(4) << angle;
```

程序员可以根据需要以 `smanip` 的风格定义新的操纵器。这样做不需要修改标准库模板和类的定义。

标准库操纵器在 §38.4.5.2 中描述。
