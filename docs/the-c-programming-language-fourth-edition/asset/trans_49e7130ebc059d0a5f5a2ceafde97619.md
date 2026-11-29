

## 第 39.2.1 节

### 命名区域设置

要查看你当前的“首选区域设置”，可以写：

```
locale loc("");
cout << loc.name() << '\n';
```

在我的 Windows 笔记本电脑上，我得到的是：

English_United States.1252

在我的 Linux 机器上，我得到的是：

en_US.UTF-8

C++ 并没有对区域设置的名称进行标准化。相反，POSIX 和 Microsoft 等各种各样的组织针对不同的编程语言维护着各自（且互不相同）的标准。例如：

### GNU 区域设置名称示例（基于 POSIX）

- ja_JP
  日本的日语
- da_DK
  丹麦的丹麦语
- en_DK
  丹麦的英语
- de_CH
  瑞士的德语
- **de_DE**
  德国的德语
- **en_GB**
  英国的英语
- **en_US**
  美国的英语
- **fr_CA**
  加拿大的法语
- **de_DE**
  德国的德语
- **de_DE@euro**
  德国的德语，带欧元符号 €
- **de_DE.utf8**
  德国的德语，使用 UTF-8
- **de_DE.utf8@euro**
  德国的德语，使用 UTF-8 并带欧元符号 €

POSIX 推荐使用这样的格式：小写的语言名称，可选地后跟一个大写的国家名称，再可选地后跟一个编码说明符，例如 sv_FI@euro（芬兰的瑞典语，包含欧元符号）。

### Microsoft 区域设置名称示例

- Arabic_Qatar.1256
- Basque.Spain.1252
- Chinese_Singapore.936
- English_United Kingdom.1252
- English_United States.1252
- French_Canada.1252
- Greek_Greece.1253
- Hebrew_Israel.1255
- Hindi_India.1252
- Russian_Russia.1251

Microsoft 使用一个语言名称，后跟一个国家名称，再可选地后跟一个代码页编号。一个 _代码页_ 是一种命名的（或编号的）字符编码。

大多数操作系统都有为程序设置默认区域设置的方法。通常这是通过 `LC_ALL`、`LC_COLLATE` 和 `LANG` 之类的环境变量名来完成的。往往在一个人初次接触某个系统时，就会为该人选择一个适合他的区域设置。

例如，我预计一个把 Linux 系统配置为默认使用阿根廷西班牙语的人，会发现 `locale{""}` 的含义就是 `locale{"es_AR"}`。然而，这些名称在不同平台之间并未标准化。因此，要在某个给定系统上使用命名的 `locales`，程序员必须查阅系统文档并进行试验。

通常来说，避免在程序文本中嵌入**区域设置**名称字符串是个好主意。在程序文本中提及一个文件名或系统常量会限制程序的可移植性，并且常常迫使想要把程序适配到新环境中的程序员去寻找并修改这样的值。提及区域设置名称字符串会带来类似令人不快的后果。相反，可以从程序的执行环境中获取区域设置（例如使用 locale("")），或者通过读取文件来获取。另一种做法是，程序可以请求用户通过输入一个字符串来指定备用的区域设置。例如：

```
void user_set_locale(const string& question)
{
    cout << question;
    // e.g., "If you want to use a different locale, please enter its name"
    string s;
    cin >> s;
    locale::global(locale{s}); // set global locale as specified by user
}
```

通常更好的做法是让非专业用户从一组候选中挑选。实现这一点的函数需要知道系统在何处以及如何保存其区域设置。例如，许多 Linux 系统把它们的区域设置保存在 /usr/share/locale 目录中。

如果字符串参数没有指向一个已定义的区域设置，构造函数会抛出 runtime_error 异常（§30.4.1.1）。例如：

```
void set_loc(locale& loc, const char* name)
try
{
    loc = locale{name};
}
catch (runtime_error&) {
    cerr << "locale: " << name << '\n';
    // ...
}
```

如果一个区域设置有名称字符串，name() 将返回它。如果没有，name() 将返回 string("*")。名称字符串主要是一种引用存储在执行环境中的区域设置的方式。其次，名称字符串可以用作调试的辅助手段。例如：

```
void print_locale_names(const locale& my_loc)
{
    cout << "name of current global locale: " << locale().name() << "\n";
    cout << "name of classic C locale: " << locale::classic().name() << "\n";
    cout << "name of \"user's preferred locale\": " << locale("").name() << "\n";
    cout << "name of my locale: " << my_loc.name() << "\n";
}
```

### 39.2.1.1 构造新的区域设置

新的区域设置是通过取一个已有的区域设置并添加或替换刻面（facet）而构造出来的。通常，新的区域设置只是已有区域设置的一个微小变体。例如：

```
void f(const locale& loc, const My_money_io* mio) // My_money_io defined in §39.4.3.1
{
    locale loc1(locale{"POSIX"}, loc, locale::monetary); // use monetary facets from loc
    locale loc2 = locale(locale::classic(), mio); // classic plus mio
    // ...
}
```

这里，loc1 是 POSIX 区域设置的一个副本，被修改为使用 loc 的货币刻面（§39.4.3）。类似地，loc2 是 C 区域设置的一个副本，被修改为使用一个 My_money_io（§39.4.3.1）。生成的区域设置可以表示如下：

```
collate<char> :
    classic():
        compare()
loc2:
    hash()
```

```
...
numpunct<char> :
    decimal_point()
    curr_symbol()
...
```

```
My_money_io:
    decimal_point()
    curr_symbol()
...
```

如果 Facet* 参数（这里是 My_money_io）为 nullptr，那么生成的区域设置就只是 locale 参数的一个副本。

在构造 locale{loc,f} 时，f 参数必须指明一个具体的刻面类型。单纯的 facet* 是不够的。例如：

```
void g(const locale::facet* mio1, const money_put<char>* mio2)
{
    locale loc3 = locale(locale::classic(), mio1);
    // error: type of facet not known
    locale loc4 = locale(locale::classic(), mio2);
    // OK: type of facet known (money_put<char>)
    // ...
}
```

locale 使用 Facet* 参数的类型在编译期确定刻面的类型。

具体来说，locale 的实现使用刻面的标识类型 facet::id（§39.3）来在区域设置中找到该刻面（§39.3.1）。构造函数 template<class Facet> locale(const locale& x, Facet* f); 是语言内部为程序员提供的、用于提供一个将通过区域设置来使用的刻面的唯一机制。其他区域设置由实现者以命名区域设置的形式提供（§39.2.1）。命名区域设置可以从程序的执行环境中取得。一个了解为此所用的实现特定机制的程序员，或许能够添加新的区域设置。

locale 的构造函数集合的设计使得每个刻面的类型要么由类型推导（Facet 模板参数）得知，要么因为它来自另一个（知道其类型的）区域设置而得知。指定一个 category 参数会间接地指定刻面的类型，因为区域设置知道这些类别中刻面的类型。这意味着 locale 类能够（而且确实）跟踪刻面的类型，从而能以最小的开销对它们进行操作。

locale::id 成员类型被 locale 用来标识刻面类型（§39.3）。

没有办法修改一个区域设置。相反，locale 操作提供了从已有区域设置生成新区域设置的方式。区域设置在创建之后不可变这一事实对运行时效率至关重要。这使得使用**区域设置**的人可以调用**刻面**的虚函数并缓存返回的值。例如，**istream** 可以知道用什么字符来表示小数点、以及 **true** 如何表示，而不必在每次读取一个数字时调用 **decimal_point()**、每次读取到 **bool** 时调用 **truename()**（§39.4.2）。只有对该流调用 **imbue()**（§38.4.5.1）才会使这样的调用返回不同的值。

## 39.2.2 比较字符串

按照某个**区域设置**比较两个**字符串**，可能是 I/O 之外**区域设置**最常见的用途。因此，**locale** 直接提供了这一操作，这样用户就不必自己基于 **collate** 刻面（§39.4.1）去构建比较函数。这个**字符串**比较函数被定义为 **locale** 的 **operator()()**。例如：

```
void user(const string& s1, const string& s2, const locale& my_locale)
{
    if (my_locale(s1, s2)) {
        // is s1 < s2 according to my_locale?
        // ...
    }
}
```

把比较函数作为 () 运算符，使它可以直接用作谓词（§4.5.4）。

例如：

```
void f(vector<string>& v, const locale& my_locale)
{
```

