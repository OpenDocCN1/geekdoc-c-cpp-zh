

```cpp
class Message { // a Message points to the first and the last lines of a message
    Line_iter first;
    Line_iter last;
public:
    Message(Line_iter p1, Line_iter p2) :first(p1), last(p2) { }
    Line_iter begin() const { return first; }
    Line_iter end() const { return last; }
};
// ...
}
```

我们将 Mail_file 定义为一个保存文本行和消息的结构体：

```cpp
typedef vector<Message>::const_iterator Mess_iter;
struct Mail_file { // a Mail_file holds all the lines from a file
    // and simplifies access to messages
    string name; // file name
    vector<string> lines; // the lines in order
    vector<Message> m; // Messages in order
    Mail_file(const string& n); // read file n into lines
    Mess_iter begin() const { return m.begin(); }
    Mess_iter end() const { return m.end(); }
};
```

请注意，我们向数据结构添加了迭代器，以便轻松地系统地遍历它们。我们这里实际上不会使用标准库算法，但如果我们想使用，这些迭代器就可以实现这一点。

要在消息中查找信息并提取它，我们需要两个辅助函数：

```cpp
// find the name of the sender in a Message;
// return true if found
// if found, place the sender's name in s:
bool find_from_addr(const Message* m, string& s);
```

```cpp
// return the subject of the Message, if any, otherwise "";
string find_subject(const Message* m);
```

最后，我们可以编写一些代码来从文件中提取信息：

```cpp
int main()
{
    Mail_file mfile("my-mail-file.txt"); // initialize mfile from a file

    // first gather messages from each sender together in a multimap:

    multimap<string, const Message*> sender;

    for (Mess_iter p = mfile.begin(); p!=mfile.end(); ++p) {
        const Message& m = *p;
        string s;
        if (find_from_addr(&m,s))
            sender.insert(make_pair(s,&m));
    }

    // now iterate through the multimap
    // and extract the subjects of John Doe's messages:

    typedef multimap<string, const Message*>::const_iterator MCI;
    pair<MCI,MCI> pp = sender.equal_range("John Doe");
    for(MCI p = pp.first; p!=pp.second; ++p)
        cout << find_subject(p->second) << '\n';
}
```

让我们详细看看映射的使用。我们使用 multimap（§20.10，§B.4），因为我们想将来自同一地址的许多消息聚集在一处。标准库 multimap 正好做到这一点（使访问具有相同键的元素变得容易）。显然（也是典型的），我们的任务分为两部分：

- 构建映射。
- 使用映射。

我们通过遍历所有消息并使用 insert() 将它们插入 multimap 来构建 multimap：

```cpp
for (Mess_iter p = mfile.begin(); p!=mfile.end(); ++p) {
    const Message& m = *p;
    string s;
    if (find_from_addr(&m,s))
        sender.insert(make_pair(s,&m));
}
```

放入映射的是一个 (key,value) 对，我们使用 `make_pair()` 来创建它。我们使用自制的 `find_from_addr()` 来查找发件人的姓名。我们使用空字符串来表示未找到地址。

为什么我们要引入引用 `m` 并传递它的地址？为什么不直接使用 `p` 并说 `find_from_addr(p,s)`？因为尽管我们知道 `Mess_iter` 指向一个 `Message`，但不能保证它被实现为指针。

我们为什么先将 `Messages` 放入 `vector`，然后再构建 `multimap`？为什么不直接将 `Messages` 放入 `map`？原因很简单且根本：

- 首先，我们构建一个可用于多种用途的通用结构。
- 然后，我们将其用于特定应用程序。

这样，我们就构建了一组或多或少可重用的组件。如果我们立即在 `Mail_file` 中构建一个 `map`，那么每当想要执行不同任务时，就不得不重新定义它。特别是，我们的 `multimap`（被有意义地命名为 `senders`）是根据消息的 Address 字段排序的。大多数其他应用程序不会发现该顺序特别有用：它们可能正在查看 Return 字段、Recipients、Copy-to 字段、Subject 字段、时间戳等。

分阶段构建应用程序的这种方式（有时各部分被称为 *层*）可以大大简化程序的设计、实现、文档和维护。关键在于每个部分只做一件事，并且以直截了当的方式去做。另一方面，一次性做所有事情需要巧妙的设计。显然，我们的“从电子邮件标头提取信息”程序只是一个微小的应用示例。保持事物分离、模块化以及逐步构建应用程序的价值随规模的增加而增加。

要提取信息，我们只需使用 `equal_range()` 函数（§B.4.10）查找所有键为“John Doe”的条目。然后遍历 `equal_range()` 返回的序列（first,second）中的所有元素，使用 `find_subject()` 提取主题：

```cpp
typedef multimap<string, const Message*>::const_iterator MCI;
pair<MCI,MCI> pp = sender.equal_range("John Doe");
for (MCI p = pp.first; p!=pp.second; ++p)
    cout << find_subject(p->second) << '\n';
```

当我们遍历映射的元素时，我们得到一系列 (key,value) 对，与所有对一样，第一个元素（这里是字符串键）称为 first，第二个（这里是 Message 值）称为 second（§21.6）。

## 23.4.1 实现细节

显然，我们需要实现我们使用的函数。将此作为练习题留给读者虽然可以节省纸张，但我们决定使此示例完整。Mail_file 构造函数打开文件并构建 lines 和 m 向量：

```cpp
Mail_file::Mail_file(const string& n)
// open file named n
// read the lines from "n" into "lines"
// find the messages in the lines and compose them in m
// for simplicity assume every message is ended by a "-----" line
{
 ifstream in(n.c_str()); // open the file
 if (!in) {
 cerr << "no " << n << '\n';
 exit(1); // terminate the program
 }

 string s;
 while (getline(in,s)) lines.push_back(s); // build the vector of lines

 Line_iter first = lines.begin(); // build the vector of Messages
 for (Line_iter p = lines.begin(); p!=lines.end(); ++p) {
 if (*p == "-----") { // end of message
 m.push_back(Message(first,p));
 first = p+1; // ----- not part of message
 }
 }
}
```

错误处理比较简单。如果这是我们打算给朋友使用的程序，我们就得做得更好。

## 尝试一下

什么是“更好的错误处理”？修改 Mail_file 的构造函数以处理与使用“-----”相关的可能格式错误。

find_from_addr() 和 find_subject() 函数是简单的占位符，直到我们能更好地识别文件中的信息（使用正则表达式 §23.6–10）：

```cpp
int is_prefix(const string& s, const string& p)
// is p the first part of s?
{
    int n = p.size();
    if (string(s,0,n)==p) return n;
    return 0;
}
```

```cpp
bool find_from_addr(const Message* m, string& s)
{
    for(Line_iter p = m->begin(); p!=m->end(); ++p)
        if (int n = is_prefix(*p,"From: ")) {
            s = string(*p,n);
            return true;
        }
    return false;
}
```

```cpp
string find_subject(const Message* m)
{
    for(Line_iter p = m->begin(); p!=m->end(); ++p)
        if (int n = is_prefix(*p,"Subject: ")) return string(*p,n);
    return "";
}
```

请注意我们使用子字符串的方式：string(s,n) 构建一个由 s 从 s[n] 开始的尾部组成的字符串（s[n]..s[size()-1]），而 string(s,0,n) 构建一个由字符 s[0]..s[n-1] 组成的字符串。由于这些操作实际构建新字符串并复制字符，因此在性能重要的地方应谨慎使用。

find_from_addr() 和 find_subject() 函数为什么如此不同？例如，一个返回 bool，另一个返回 string。它们不同是因为我们想要说明一个观点：

- find_from_addr() 区分了找到地址为空的地址行（""）和找不到地址行的情况。在第一种情况下，find_from_addr() 返回 true（因为它找到了地址）并将 s 设置为 ""（因为地址恰好为空）。在第二种情况下，它返回 false（因为没有地址行）。

- find_subject() 如果主题为空或没有主题行，则返回 ""。

