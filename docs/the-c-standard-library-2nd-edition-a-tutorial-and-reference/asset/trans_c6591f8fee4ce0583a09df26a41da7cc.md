

```cpp
public:
// constructors
explicit vector(const Allocator& = Allocator());
explicit vector(size_type num, const T& val = T()),
const Allocator& = Allocator());
template <typename InputIterator>
vector(InputIterator beg, InputIterator end,
const Allocator& = Allocator());
vector(const vector<T,Allocator>& v);
...
};
```

用 num 个值为 val 的元素初始化 vector 的第二个构造函数可以如下实现：

```cpp
namespace std {
template <typename T, typename Allocator>
vector<T,Allocator>::vector(size_type num, const T& val,
const Allocator& a)
: alloc(a) // initialize allocator
{
// allocate memory
sizeElems = numElems = num;
elems = alloc.allocate(num);
// initialize elements
for (size_type i=0; i<num; ++i) {
// initialize ith element
alloc.construct(&elems[i],val);
}
}
}
```

| 表达式 | 作用 |
| :--- | :--- |
| uninitialized_fill(beg,end,val) | 用 val 初始化 [beg,end) |
| uninitialized_fill_n(beg,num,val) | 用 val 初始化从 beg 开始的 num 个元素 |
| uninitialized_copy(beg,end,mem) | 用 [beg,end) 的元素初始化从 mem 开始的元素 |
| uninitialized_copy_n(beg,num,mem) | 用从 beg 开始的元素初始化从 mem 开始的 num 个元素（自 C++11 起） |

## 表 19.2. 未初始化内存的便捷函数

然而，对于未初始化内存的初始化，C++ 标准库提供了一些便捷函数（表 19.2）。使用这些函数，构造函数的实现变得更加简单：

```cpp
namespace std {
    template <typename T, typename Allocator>
    vector<T,Allocator>::vector(size_type num, const T& val,
                                const Allocator& a)
    : alloc(a) // initialize allocator
    {
        // allocate memory
        sizeElems = numElems = num;
        elems = alloc.allocate(num);

        // initialize elements
        uninitialized_fill_n(elems, num, val);
    }
}
```

成员函数 reserve()（在不改变元素数量的情况下预留更多内存，参见第 7.3.1 节，第 271 页）可以如下实现：

```cpp
namespace std {
    template <typename T, typename Allocator>
    void vector<T,Allocator>::reserve(size_type size)
    {
        // reserve() never shrinks the memory
        if (size <= sizeElems) {
            return;
        }

        // allocate new memory for size elements
        T* newmem = alloc.allocate(size);

        // copy old elements into new memory
        uninitialized_copy(elems,elems+numElems,newmem);

        // destroy old elements
        for (size_type i=0; i<numElems; ++i) {
            alloc.destroy(&elems[i]);
        }

        // deallocate old memory
        alloc.deallocate(elems,sizeElems);

        // so, now we have our elements in the new memory
        sizeElems = size;
        elems = newmem;
    }
}
```

## 原始存储迭代器

此外，提供了类 raw_storage_iterator 来遍历未初始化内存以对其进行初始化。因此，你可以使用任何带有 raw_storage_iterator 的算法，用该算法的结果值来初始化内存。

例如，以下语句使用范围 [x.begin(),x.end()) 中的值来初始化 elems 所指向的存储：

```cpp
copy(x.begin(), x.end(),
     raw_storage_iterator<T*,T>(elems));
```

第一个模板参数（此处为 T*）必须是元素类型的输出迭代器。第二个模板参数（此处为 T）必须是元素的类型。

## 临时缓冲区

在代码中，你可能还会发现 get_temporary_buffer() 和 return_temporary_buffer()。它们用于处理在函数内部短期临时使用的未初始化内存。请注意，get_temporary_buffer() 可能返回的内存少于预期。因此，get_temporary_buffer() 返回一个包含内存地址和内存大小（以元素为单位）的 pair。以下是使用示例：

```cpp
void f()
{
// allocate memory for num elements of type MyType
pair<MyType*,std::ptrdiff_t> p
= get_temporary_buffer<MyType>(num);
if (p.second == 0) {
// could not allocate any memory for elements
...
}
else if (p.second < num) {
// could not allocate enough memory for num elements
// however, don't forget to deallocate it
}
...
}
// do your processing
...

// free temporarily allocated memory, if any
if (p.first != 0) {
    return_temporary_buffer(p.first);
}
}
```

然而，使用 get_temporary_buffer() 和 return_temporary_buffer() 编写异常安全代码相当复杂，因此它们通常不再用于库实现中。

## 参考文献

此参考文献列出了本书中提及、改编或引用的资源。如今，许多编程进展出现在电子论坛中，这些论坛也在此列出。

网站通常比书籍和文章不稳定得多。此处列出的互联网链接将来可能无效，因此我在此网站上提供本书的链接列表，该网站预计将保持稳定：http://www.cppstdlib.com。

### 新闻组和论坛

互联网还提供了关于编程、C++、C++ 标准库和 STL 的多样化论坛或新闻组集合。其中一些是受管理的，这在很大程度上提高了论坛的质量，因为每个提交都会以某种方式检查其适当性。

最重要的新闻组和论坛如下：

- 新闻组 comp.lang.c++.moderated，一个用于 C++ 技术讨论的受管理论坛（参见 http://groups.google.com/group/comp.lang.c++.moderated/about）
- 新闻组 comp.std.c++，一个用于 C++ 标准讨论的受管理论坛（参见 http://groups.google.com/group/comp.std.c++/about）
- 论坛 stackoverflow.com，一个用于编程讨论的受管理论坛，你可以使用标签，例如 c++ 或 c++11，用于 C++ 特定主题（参见 http://stackoverflow.com/tags/c++/info）
- 新闻组 comp.lang.c++，一个用于 C++ 讨论的非受管理论坛（参见 http://groups.google.com/group/comp.lang.c++/about）
- 新闻组 alt.comp.lang.learn.c-c++，一个面向 C 和 C++ 初学者的非受管理论坛（参见 http://groups.google.com/group/alt.comp.lang.learn.c-c++/about）

## 书籍和网站

- [Abrahams:RValues]
  Dave Abrahams. 使用右值引用移动它
  http://cpp-next.com/archive/2009/09/move-it-with-rvalue-references/

- [Austern:STL]
  Matthew H. Austern. 泛型编程与 STL：使用和扩展 C++ 标准模板库。Reading, MA: Addison-Wesley, 1998

- [Becker:LibExt]
  Pete Becker. C++ 标准库扩展：教程与参考。Reading, MA: Addison-Wesley, 2007

- [Becker:RValues]
  Thomas Becker. C++ 右值引用详解
  http://thbecker.net/articles/rvalue_references/section_01.html

- [Boehm:C++MM]
  Hans J. Boehm. C++ 的线程与内存模型
  http://www.hpl.hp.com/personal/Hans_Boehm/c++mm/

- [BoehmAdve:MemMod]
  Hans J. Boehm 和 Sarita V. Adve. C++ 并发内存模型的基础
  http://www.hpl.hp.com/techreports/2008/HPL-2008-56.html

- [Boost]
  Boost C++ 库
  http://www.boost.org/

- [Breymann:STL]
  Ulrich Breymann. 使用 STL 设计组件。Bonn, Germany: Addison-Wesley, 1999

- [C++Std1998]
  ISO. 信息技术——编程语言——C++。文档号 ISO/IEC 14882:1998。ISO/IEC, 1998

- [C++Std2003]
  ISO. 信息技术——编程语言——C++，第二版。文档号 ISO/IEC 14882-2003。ISO/IEC, 2003

- [C++Std2011]
  ISO. 信息技术——编程语言——C++，第三版。文档号 ISO/IEC 14882-2011。ISO/IEC, 2011

- [C++Std2011Draft]
  Pete Becker（编）。C++（C++11）编程语言标准工作草案
  http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3242.pdf

- [ECMAScript]
  Ecma International. ECMAScript 语言规范（ECMA-262）
  http://www.ecma-international.org/publications/standards/Ecma-262.htm

- [Eggink:C++IO]
  Bernd Eggink. C++ iostreams 库。München, Germany: Hanser Verlag, 1995

- [EllisStroustrup:ARM]
  Margaret A. Ellis 和 Bjarne Stroustrup. C++ 参考手册注释版（ARM）。Reading, MA: Addison-Wesley, 1990

- [HoadZobel:HashCombine]
  Timothy C. Hoad 和 Justin Zobel. 识别版本化和剽窃文档的方法
  http://www.cs.rmit.edu.au/jz/fulltext/jasist-tch.pdf

- [GlassSchuchert:STL]
  Graham Glass 和 Brett Schuchert. STL <入门>。Englewood Cliffs, NJ: Prentice-Hall, 1996

- [GoF:DesignPatterns]
  Erich Gamma, Richard Helm, Ralph Johnson, 和 John Vlissides. 设计模式：可复用面向对象软件的基础。Reading, MA: Addison-Wesley, 1994

- [ISO639:LangCodes]
  语言名称表示代码
  http://www.loc.gov/standards/iso639-2/php/English_list.php

- [ISO3166:CodeTab]
  ISO 3166-1 解码表
  http://www.iso.org/iso/support/country_codes/iso_3166_code_lists/
  iso-3166-1_decoding_table.htm

- [ISOLatin1]
  ISO/IEC 8859-1
  http://en.wikipedia.org/wiki/ISO_8859-1

- [ISOLatin9]
  ISO/IEC 8859-15
  http://en.wikipedia.org/wiki/ISO_8859-15

- [JustThread]
  Anthony Williams. C++ 标准线程库
  http://www.stdthread.co.uk/

