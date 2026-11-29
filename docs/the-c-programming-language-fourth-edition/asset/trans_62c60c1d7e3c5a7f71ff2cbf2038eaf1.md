

grouping() 返回的字符串中的字符被读作一系列小的整数值。

每个数字指定一组中的位数。字符 0 指定最右边的一组（最低有效位），字符 1 指定其左边的一组，依此类推。因此，"\004\002\003" 描述的是一个像 123-45-6789 这样的数字（前提是你使用 '-' 作为分隔字符）。如有必要，分组模式中的最后一个数字会被重复使用，所以 "\003" 等价于 "\003/\003/\003"。分组最常见的用途是让大数更易读。grouping() 和 thousands_sep() 函数定义了整数以及浮点值整数部分的输入和输出格式。

我们可以通过派生自 numpunct 来定义一种新的标点风格。例如，我可以定义 facet My_punct，用空格将整数值的数字按三位一组进行分组，并用欧式逗号作为浮点值的“小数点”：

```
class My_punct : public numpunct<char> {
public:
explicit My_punct(size_t r = 0):numpunct<char>(r) {}
protected:
char do_decimal_point() const override { return ','; }
// comma
char do_thousands_sep() const override { return '_'; }
// underscore
string do_grouping() const override { return "\003"; }
// 3-digit groups
};
```

```
void f()
{
cout << "style A: " << 12345678
<< " *** " << 1234567.8
<< " *** " << fixed << 1234567.8 << '\n'; cout << defaultfloat;
// reset floating format
locale loc(locale(),new My_punct);
cout.imbue(loc);
cout << "style B: " << 12345678
<< " *** " << 1234567.8
<< " *** " << fixed << 1234567.8 << '\n';
}
```

这会输出：

```
style A: 12345678 *** 1.23457e+06 *** 1234567.800000
style B: 12_345_678 *** 1_234_567,800000 *** 1_234_567,800000
```

注意，imbue() 会将其参数的副本存储在其流中。因此，即使该 locale 的原始副本已被销毁，流仍可依赖已嵌入的 locale。如果某个 iostream 设置了其 boolalpha 标志（§38.4.5.1），则分别使用 truename() 和 falsename() 返回的字符串来表示 true 和 false；否则使用 1 和 0。

提供了 numpunct 的 _byname 版本（§39.4、§39.4.1）：

```
template<class C>
class numpunct_byname : public numpunct<C> {
// ...
};
```

### 39.4.2.2 数值输出

当写入流缓冲区（§38.6）时，ostream 依赖 num_put facet：num_put<C,Out=ostreambuf_iterator<C>> facet（§iso.22.4.2.2）将值 v 放入流 s 的缓冲区位置 b

```
put(Out b, ios_base& s, C fill, bool v) const;
put(Out b, ios_base& s, C fill, long v) const;
put(Out b, ios_base& s, C fill, long long v) const;
put(Out b, ios_base& s, C fill, unsigned long v) const;
put(Out b, ios_base& s, C fill, unsigned long long v) const;
put(Out b, ios_base& s, C fill, double v) const;
put(Out b, ios_base& s, C fill, long double v) const;
put(Out b, ios_base& s, C fill, const void* v) const;
```

put() 的返回值是定位在最后一个写入字符位置之后的迭代器。

num_put 的默认特化（即用于访问字符的迭代器类型为 ostreambuf_iterator<C> 的那个）是标准 locale 的一部分（§39.4）。若要使用 num_put 写入别处，我们必须定义一个合适的特化。例如，下面是一个用于写入字符串的非常简单的 num_put：

```
template<class C>
class String_numput : public num_put<C,typename basic_string<C>::iterator> {
public:
String_numput() : num_put<C,typename basic_string<C>::iterator>{1} {}
};
```

我并不打算让 String_numput 进入某个 locale，所以我使用构造函数参数来保持普通的生命周期规则。预期的用法大致如下：

```
void f(int i, string& s, int pos) // format i into s starting at pos
{
String_numput<char> f;
f.put(s.begin()+pos,cout,'j'); // format i into s; use cout's formatting rules
}
```

ios_base 参数（这里是 cout）提供了关于格式化状态和 locale 的信息。例如：

```
void test(istream& io)
{
locale loc = io.getloc();
wchar_t wc = use_facet<ctype<char>>(loc).widen(c);
// char to C conversion
string s = use_facet<numpunct<char>>(loc).decimal_point();
// default: '.'
string false_name = use_facet<numpunct<char>>(loc).falsename();
// default: "false"
}
```

像 num_put<char> 这样的标准 facet 通常通过标准 I/O 流函数被隐式使用。因此，大多数程序员无需了解它。然而，标准库函数对这些 facet 的使用很有趣，因为它们展示了 I/O 流如何工作以及如何使用 facet。一如既往，标准库提供了有趣编程技巧的示例。

使用 num_put，ostream 的实现者可能会这样写：

```
template<class C, class Tr>
basic_ostream<C,Tr>& basic_ostream<C,Tr>::operator<<(double d)
{
	sentry guard(*this); // see §38.4.1

	if (!guard) return *this;

	try {
		if (use_facet<num_put<C,Tr>>(*getloc()).put(*this,
			*this,this->fill(),d).failed()) setstate(badbit);
	}
	catch (...) {
		handle_ioexception(*this);
	}

	return *this;
}
```

这里发生了很多事情。sentry 确保所有前缀和后缀操作都被执行（§38.4.1）。我们通过调用其成员函数 getloc() 获取 ostream 的 locale（§38.4.5.1）。我们使用 use_facet 从该 locale 中提取 num_put（§39.3.1）。完成这些后，我们调用合适的 put() 函数来完成真正的工作。可以从 ostream 构造 ostreambuf_iterator（§38.6.3），并且 ostream 可以隐式转换为它的基类 ios_base（§38.4.4），所以 put() 的前两个参数很容易提供。

调用 put() 会返回其输出迭代器参数。这个输出迭代器是从 basic_ostream 获得的，所以它是一个 ostreambuf_iterator。因此，可以使用 failed()（§38.6.3）来测试失败，并允许我们适当地设置流状态。

我没有使用 has_facet，因为标准 facet（§39.4）保证存在于每个 locale 中。如果该保证被违反，则会抛出 bad_cast（§39.3.1）。

put() 函数调用虚函数 do_put()。因此，可能会执行用户定义的代码，并且 operator<<() 必须准备好处理由重写的 do_put() 抛出的异常。此外，某些字符类型可能不存在 num_put，所以 use_facet() 可能会抛出 bad_cast（§39.3.1）。

对于内置类型（如 double）的 << 的行为由 C++ 标准定义。因此，问题不在于 handle_ioexception() 应该做什么，而在于它应该如何做标准所规定的事情。如果该 ostream 的异常状态中设置了 badbit（§38.3），则异常会被简单地重新抛出。否则，异常通过设置流状态并继续来处理。

无论哪种情况，都必须在流状态中设置 badbit（§38.4.5.1）：

```
template<class C, class Tr>
void handle_ioexception(basic_ostream<C,Tr>& s)// called from catch-clause
{
if (s.exceptions()&ios_base::badbit) {
try {
s.setstate(ios_base::badbit); // might throw basic_ios::failure
}
catch(...) {
 // ... do nothing ...
}
throw;
// re-throw
}
s.setstate(ios_base::badbit);
}
```

需要 try 块是因为 setstate() 可能会抛出 basic_ios::failure（§38.3、§38.4.5.1）。然而，如果异常状态中设置了 badbit，operator<<() 必须重新抛出导致调用 handle_ioexception() 的异常（而不是简单地抛出 basic_ios::failure）。

对于内置类型（如 double）的 << 必须通过直接写入流缓冲区来实现。当为自定义类型编写 << 时，我们通常可以通过用现有类型的输出来表示自定义类型的输出，从而避免由此产生的复杂性（§39.3.2）。

### 39.4.2.3 数值输入

当从流缓冲区读取（§38.6）时，istream 依赖 num_get facet：num_get<In= istreambuf_iterator<C>> facet（§iso.22.4.2.1）使用来自 s 的格式化规则将 [b:e) 读入 v，通过设置 r 报告错误

```
In get(In b, In e, ios_base& s, ios_base::iostate& r, bool& v) const;
```

在

