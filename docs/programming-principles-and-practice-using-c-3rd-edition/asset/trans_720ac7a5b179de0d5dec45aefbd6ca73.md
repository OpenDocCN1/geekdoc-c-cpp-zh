

如果我们到达中间而未发现差异，则返回 true。我们建议你查看这段代码，以确保当字符串中没有字母、只有一个字母、字母数为偶数以及字母数为奇数时，代码都是正确的。当然，我们不应仅依赖逻辑来验证代码的正确性，还应该进行测试。我们可以这样测试 is_palindrome()：

```
int main()
{
    for (string s; cin>>s; ) {
        cout << s << " is ";
        if (!is_palindrome(s))
            cout << "not ";
        cout << " a palindrome\n";
    }
}
```

基本上，我们之所以使用 string，是因为“字符串适合处理单词。”将以空白符分隔的单词读入 string 非常简单，而且 string 知道自己的大小。如果我们想要使用包含空白符的字符串来测试 is_palindrome()，本可以使用 getline() 读取（11.5 节）。那样的话，ah ha 和 as df fd sa 都会被判定为回文。

## 16.5.2 使用数组的回文

如果没有 string（或 vector），不得不使用数组来存储字符，该怎么办？让我们来看看：

```
bool is_palindrome(const char s[], int n)
// s points to the first char of an array of n characters
{
    int first = 0;        // index of first letter
    int last = n-1;       // index of last letter
    while (first < last) { // we haven't reached the middle
        if (s[first]!=s[last])
            return false; // move forward
        ++first;          // move backward
        --last;
    }
    return true;
}
```

要测试 is_palindrome()，我们首先需要将字符读入数组。一种安全的做法（即不会导致数组溢出的风险）如下：

```
istream& read_word(istream& is, char* buffer, int max)
// read at most max-1 characters from is into buffer
{
    is.width(max);        // read at most max-1 characters in the next >>
    is >> buffer;         // read whitespace-terminated word and add zero after the last character read
    return is;
}
```

适当设置 istream 的 width 可以防止下一次 >> 操作时发生缓冲区溢出。不幸的是，这也意味着我们不知道读取是因遇到空白符而结束，还是因为缓冲区已满（因此需要读取更多字符）。此外，谁还记得输入时 width() 行为的细节呢？标准库的 string 和 vector 作为输入缓冲区要好得多，因为它们可以根据输入量自动扩展。需要那个终止字符 0，是因为许多流行的字符数组操作（C 风格字符串）都假设存在终止零。使用 read_word() 我们可以编写

```
int main()
{
    constexpr int max = 128;
    for (char s[max]; read_word(cin,s,max); ) {
        cout << s << " ";
        if (!is_palindrome(s,strlen(s)))
            cout << "not";
        cout << " is a palindrome\n";
    }
}
```

strlen(s) 调用返回 read_word() 调用后数组中的字符数，而 cout<<s 输出数组中直到终止字符 0 之前的字符。

我们认为这种“数组方案”比“字符串方案”要混乱得多，如果试图认真处理长字符串的可能性，情况会更糟。参见练习 10。

## 16.5.3 使用指针的回文

与其使用索引来标识字符，不如使用指针：

```
bool is_palindrome(const char* first, const char* last)
// first points to the first char, last to the last letter
{
    while (first < last) { // we haven’t reached the middle
        if (*first != *last)
            return false;
        ++first; // move forward
        --last; // move backward
    }
    return true;
}
```

这可以说是迄今为止最简洁的 is_palindrome()，但其简洁是通过将确定范围的任务推给其使用者来实现的：

```
int main()
{
    const int max = 128;
    for (char s[max]; read_word(cin,s,max); ) {
        cout << s << " is";
if (!(is_palindrome(&s[0],&s[strlen(s)-1])))
    cout << " not";
    cout << " a palindrome\n";
}
```

只是为了好玩，我们这样重写 is_palindrome()：

```
bool is_palindrome(const char* first, const char* last)
    // If first points to the first letter, last to the last letter
{
    if (first==last)
        return (first==last) ? is_palindrome(first+1,last-1) : false;
    return true;
}
```

当我们重新表述回文的定义时，这段代码就显而易见了：如果一个单词的首尾字符相同，并且去掉首尾字符后得到的子串也是回文，那么这个单词就是回文。

## 16.5.4 使用 span 的回文

基本上，span 只是使用数组或指针的一种不同的、通常更好的替代方案。例如：

```
bool is_palindrome(span<char> s)
{
    return (s.size()) ? is_palindrome(s.data(),s.data()+s.size()) : true; // implemented using pointers
}
```

与所有标准库类型一样，span 拥有的有用成员函数多到本书无法一一介绍。这里，我们使用了返回 span 首元素指针的 data()。空 span 没有首元素，因此我们首先检查了 s 的大小。

这个 is_palindrome() 是如何将一种风格映射到另一种风格的示例，这里是从使用 span 的现代风格映射到使用指针的旧风格。在大型的多年项目中，随着设施和时尚的演变，同时存在多种风格并不罕见。我们也可以进行反向映射：

```
bool is_palindrome(const char* first, const char* last)
{
    return is_palindrome(span<char>{first,last-first}); // implemented using span
}
```

不幸的是，没有简单可靠的运行时测试来验证指针对 first 和 last 是否合理，因此通常最好始终使用 span：

```
bool is_palindrome(span<char> s)
{
    if (s.size()<2)
        return true;
    return (s.front()==s.back()) ? is_palindrome(span<char>{s.data()+1,s.size()-2}) : false;
}
```

## 练习

本章有两个练习：一个用于练习数组，另一个用于以大致相同的方式练习 vector。两个都要做，并比较每个所需的精力。

### 数组练习：

- [1] 定义一个全局 int 数组 ga，包含十个 int，初始化为 1、2、4、8、16 等等。
- [2] 定义一个函数 f()，接受一个 int 数组参数和一个表示数组元素个数的 int 参数。
- [3] 在 f() 中：
  - 定义一个局部 int 数组 la，包含十个 int。
  - 将 ga 的值复制到 la。
  - 打印 la 的元素。
  - 定义一个指向 int 的指针 p，并用与参数数组具有相同元素个数的在自由存储区上分配的数组对其进行初始化。
  - 将参数数组的值复制到自由存储区数组。
  - 打印自由存储区数组的元素。
  - 释放自由存储区数组。
- [4] 在 main() 中：
  - 以 ga 作为参数调用 f()。
  - 定义一个包含十个元素的数组 aa，并用前十个阶乘值对其初始化（1、2*1、3*2*1、4*3*2*1 等等）。
  - 以 aa 作为参数调用 f()。

### 标准库 vector 练习：

- [1] 定义一个全局 vector<int> gv；用十个 int 对其初始化。1、2、4、8、16 等等。
- [2] 定义一个接受 vector<int> 参数的函数 f()。
- [3] 在 f() 中：
  - 定义一个与参数 vector 具有相同元素个数的局部 vector<int> lv。
  - 将 gv 的值复制到 lv。
  - 打印 lv 的元素。
  - 定义一个局部 vector<int> lv2；将其初始化为参数 vector 的副本。
  - 打印 lv2 的元素。
- [4] 在 main() 中：
  - 以 gv 作为参数调用 f()。
  - 定义一个 vector<int> vv，并用前十个阶乘值对其初始化（1、2*1、3*2*1、4*3*2*1 等等）。
  - 以 vv 作为参数调用 f()。

### 复习

- [1] “买者自负！”是什么意思？
- [2] 什么是数组？
- [3] 如何复制数组？
- [4] 如何初始化数组？
- [5] 什么时候应该优先使用指针参数而不是引用参数？为什么？

