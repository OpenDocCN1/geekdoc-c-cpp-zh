

```
bool operator==(const Text_iterator& other) const
{ return ln==other.ln && pos==other.pos; }
bool operator!=(const Text_iterator& other) const
{ return !(*this==other); }
};
```

```
Text_iterator& Text_iterator::operator++()
{
++pos; // proceed to next character
if (pos==(*ln).end()) {
++ln; // proceed to next line
pos = (*ln).begin(); // bad if ln==line.end(); so make sure it isn't
}
return *this;
}
```

要使 Text 迭代器有用，我们需要为类 Document 配备常规的 begin() 和 end() 函数：

```
struct Document {
list<Line> line;
Text_iterator begin() // first character of first line
{ return Text_iterator(line.begin(), (*line.begin()).begin()); }
Text_iterator end() // one beyond the last character of the last line
{
auto last = line.end();
--last; // we know that the document is not empty
return Text_iterator(last, (*last).end());
}
};
```

我们需要这个古怪的 `(*line.begin()).begin()` 记法，因为我们想要 `line.begin()` 所指向内容的开头；我们也可以使用 `line.begin()->begin()`，因为标准库迭代器支持 ->。

我们现在可以这样遍历文档中的字符：

```
void print(Document& d)
{
for (auto p : d) cout << p;
}
print(my_doc);
```

将文档呈现为字符序列对很多事情都有用，但通常我们遍历文档是为了寻找比单个字符更具体的内容。例如，下面是一段删除第 n 行的代码：

```
void erase_line(Document& d, int n)
{
    if (n<0 || d.line.size()<=n) return;
    auto p = d.line.begin();
    advance(p,n);
    d.line.erase(p);
}
```

调用 advance(p,n) 会将迭代器 p 向前移动 n 个元素；advance() 是标准库函数，但我们也可以自己实现，如下所示：

```
template<typename Iter> // requires Forward_iterator<Iter>
void advance(Iter& p, int n)
{
    while (0<n) {++p; --n;}
}
```

请注意，advance() 可用于模拟下标访问。事实上，对于名为 v 的 vector，`p=v.begin(); advance(p,n); *p` 大致等价于 `v[n]=x`。请注意，“大致”的意思是 advance() 费力地逐个跳过前 n-1 个元素，而下标则直接访问第 n 个元素。对于 list，我们必须使用这种费力的方法。这是我们为 list 更灵活的元素布局所付出的代价。

对于可以前后移动的迭代器（例如 list 的迭代器），传给标准库 advance() 的负参数会将迭代器向后移动。对于支持下标访问的迭代器（例如 vector 的迭代器），标准库 advance() 会直接定位到正确的元素，而不是缓慢地使用 ++ 逐个移动。显然，标准库的 advance() 比我们的要聪明一些。这一点值得注意：通常，标准库设施投入的精力和时间比我们能负担的要多，因此应优先使用标准设施，而非 "自制方案"。

### 尝试一下

重写 advance()，使其在传入负参数时能“向后移动”。

可能，搜索是用户最直观的迭代类型。我们搜索单个单词（例如 milkshake 或 Gavin）、不容易被视为单词的字母序列（例如 secret/homestead），即一行以 secret 结尾、下一行以 homestead 开头的情况，还有正则表达式（例如 `[bB]w*ne`，即大写或小写 B 后跟 0 个或多个字母，再跟 ne；参见第 23 章）等等。让我们展示如何使用我们的 Document 布局来处理第二种情况，即查找字符串。我们使用一个简单的（非最优）算法：

- 在文档中查找搜索字符串的第一个字符。
- 检查该字符及其后续字符是否与搜索字符串匹配。
- 如果匹配，则完成；否则，查找该第一个字符的下一次出现。

为通用起见，我们采用 STL 约定，将要搜索的文本定义为由一对迭代器界定的序列。这样，我们就可以将搜索函数用于文档的任何部分，也可以用于完整文档。如果在文档中找到字符串的出现位置，我们返回指向其首字符的迭代器；如果未找到，则返回指向序列末尾的迭代器：

```
Text_iterator find_txt(Text_iterator first, Text_iterator last, const string& s)
{
    if (s.size()==0) return last; // can't find an empty string
    char first_char = s[0];
    while (true) {
        auto p = find(first,last,first_char);
        if (p==last || match(p,last,s)) return p;
        first = ++p; // look at the next character
    }
}
```

将序列末尾作为“未找到”的返回值是一项重要的 STL 约定。match() 函数非常简单，它只是比较两个字符序列。试着自己写一下。用于在字符序列中查找字符的 find() 可以说是最简单的标准库算法（§21.2）。我们可以这样使用 find_txt()：

```
auto p = find_txt(my_doc.begin(), my_doc.end(), "secret/homestead");
if (p==my_doc.end())
    cout << "not found";
else { // do something
}
```

我们的“文本处理器”及其操作非常简单。显然，我们追求的是简单性和合理的效率，而不是提供一个“功能丰富”的编辑器。不过，不要被误导，以为为任意字符序列提供高效的插入、删除和搜索是件平凡的事。我们选择这个示例，是为了说明 STL 概念（序列、迭代器和容器，如 list 和 vector）的强大与通用性，以及一些 STL 编程约定（技术），例如返回序列末尾以表示失败。请注意，如果我们愿意，可以将 Document 发展为一个 STL 容器——通过提供 text_iterator，我们已经完成了将 Document 表示为值序列的关键部分。

## 20.7 vector、list 和 string

我们为什么用 list 存储行，用 vector 存储字符？更准确地说，为什么用 list 存储行序列，用 vector 存储字符序列？此外，为什么不用 string 来保存一行？我们可以提出这个问题的一个稍微更通用的变体。我们现在已经看到四种存储字符序列的方法：

- char[]（字符数组）
- vector<char>
- string
- list<char>

对于给定问题，我们如何在它们之间选择？对于非常简单的任务，它们可以互换；也就是说，它们具有非常相似的接口。例如，给定一个迭代器，我们可以使用 ++ 遍历每个容器，并使用 * 访问字符。如果查看与 Document 相关的代码示例，我们实际上可以将 vector<char> 替换为 list<char> 或 string，而不会出现任何逻辑问题。这种互换性从根本上说是件好事，因为它允许我们根据性能进行选择。然而，在考虑性能之前，我们应该先了解这些类型的逻辑属性：每种类型能做而其他类型不能做什么？

- Elem[]：不知道自身大小。没有 begin()、end() 或其他有用的容器成员函数。无法进行系统性的范围检查。可以传递给用 C 和 C 风格编写的函数。元素在内存中连续分配。数组大小在编译时固定。比较（== 和 !=）和输出（<<）使用数组首元素的指针，而不是元素本身。
- vector<Elem>：几乎可以做所有事情，包括 insert() 和 erase()。提供下标访问。列表操作，如 insert() 和 erase()，通常涉及移动元素（对于大型元素和大量元素来说可能效率低下）。可以进行范围检查。元素在内存中连续分配。vector 可扩展（例如，使用 push_back()）。vector 的元素（连续地）存储在数组中。比较运算符（==, !=, <, <=, > 和 >=）比较元素。
- string：提供所有常见和有用的操作，以及特定的文本操作，如连接（+ 和 +=）。元素保证在内存中连续。string 可扩展。比较运算符（==, !=, <, <=, > 和 >=）比较元素。
- list<Elem>：提供所有常见和常规操作，除了下标访问。我们可以在不移动其他元素的情况下执行 insert() 和 erase()。每个元素需要额外两个字（用于链接指针）。list 可扩展。比较运算符（==, !=, <, <=, > 和 >=）比较元素。

如我们所见（§17.2、§18.6），数组在处理最低级别内存以及与用 C 编写的代码交互（§27.1.2、§27.5）时很有用且必要。除此之外，vector 是首选，因为它更易于使用、更灵活且更安全。

### 尝试一下

这些差异列表在实际代码中意味着什么？对于 char 数组、vector<char>、list<char> 和 string 中的每一种，定义一个值为 "Hello" 的变量，将其作为参数传递给函数，输出传入字符串的字符数，尝试在该函数中将其与 "Hello" 比较（以查看是否真的传递了 "Hello"），并将参数与 "Howdy" 比较，看哪个在字典中排在前面。将参数复制到同一类型的另一个变量中。

### 尝试一下

对 int 数组、vector<int> 和 list<int> 执行上述“尝试一下”练习，每个的值均为 { 1, 2, 3, 4, 5 }。

### 20.7.1 insert 和 erase

标准库 vector 是我们作为容器的默认选择。它具备大部分所需特性，因此只有在不得不的情况下才会使用替代方案。它的主要问题是在执行列表操作（insert() 和 erase()）时会移动元素；当处理元素众多或元素较大的 vector 时，这可能代价高昂。不过，不要太担心这一点。我们一直相当满意

