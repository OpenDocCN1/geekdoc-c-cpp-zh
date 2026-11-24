

基本上，我们将资源定义为必须获取，并必须由某个“资源管理器”归还（释放）或回收的东西。最简单的例子是使用 `new` 获取并使用 `delete` 归还给自由存储区的自由存储区内存。例如：

```
void suspicious(int s, int x)
{
    int* p = new int[s]; // acquire memory
    // ...
    delete[] p; // release memory
}
```

正如我们在 §17.4.6 中看到的，我们必须记住释放内存，而这并不总是容易做到。当我们将异常加入图景时，资源泄漏可能变得常见；只需无知或某些粗心大意即可。特别是，我们对诸如 `suspicious()` 之明确使用 `new` 并将生成的指针赋给局部变量的代码持有高度怀疑态度。

## 19.5.1 潜在的资源管理问题

怀疑看似无害的指针赋值（例如上述代码）的一个原因是，很难验证 `new` 是否有对应的 `delete`。至少 `suspicious()` 有一个 `delete[] p;` 语句可能会释放内存，但让我们想象一些可能导致该释放不发生的情况。我们可以在 `...` 部分放入什么来导致内存泄漏？我们发现的有问题的示例应该让你深思，并让你对这类代码持怀疑态度。它们也应该让你欣赏这种代码的简单而强大的替代方案。

也许当我们到达 `delete` 时，`p` 不再指向该对象：

```
void suspicious(int s, int x)
{
    int* p = new int[s]; // acquire memory
    // ...
    if (x) p = q; // make p point to another object
    // ...
    delete[] p; // release memory
}
```

我们放置那个 `if (x)` 是为了确保你无法知道我们是否更改了 `p` 的值。也许我们永远无法到达 `delete`：

```
void suspicious(int s, int x)
{
    int* p = new int[s];    // acquire memory
    // ...
    if (x) return;
    // ...
    delete[] p;             // release memory
}
```

也许我们永远无法到达 `delete`，因为我们抛出了异常：

```
void suspicious(int s, int x)
{
    int* p = new int[s];    // acquire memory
    vector<int> v;
    // ...
    if (s) p[x] = v.at(x);
    // ...
    delete[] p;             // release memory
}
```

正是这种最后的可能性最令我们关注。当人们最初遇到这个问题时，他们倾向于将其视为异常问题，而非资源管理问题。在误判根本原因后，他们提出了一种涉及捕获异常的解决方案：

```
void suspicious(int s, int x) // messy code
{
    int* p = new int[s];    // acquire memory
    vector<int> v;
    // ...
    try {
        if (x) p[x] = v.at(x);
        // ...
    } catch (...) {         // catch every exception
        delete[] p;         // release memory
        throw;              // re-throw the exception
    }
    // ...
    delete[] p;             // release memory
}
```

这通过增加一些代码并复制资源释放代码（这里是 `delete[] p;`）来解决问题。换句话说，这个解决方案很丑陋；更糟的是，它不易推广。考虑获取更多资源：

```
void suspicious(vector<int>& v, int s)
{
    int* p = new int[s];
    vector<int> v1;
    // ...
    int* q = new int[s];
    vector<double> v2;
    // ...
    delete[] p;
    delete[] q;
}
```

请注意，如果 `new` 无法找到可分配的自由存储区内存，它将抛出标准库异常 `bad_alloc`。`try` ... `catch` 技术对本例也适用，但你需要多个 `try`-块，代码重复且丑陋。我们不喜欢重复和丑陋的代码，因为“重复”转化为维护隐患的代码，而“丑陋”转化为难以正确编写、难以阅读且是维护隐患的代码。

### 试试这个

向此最后示例添加 `try`-块，以确保在可能抛出异常的所有情况下都能正确释放所有资源。

## 19.5.2 资源获取即初始化

幸运的是，我们不需要用复杂的 `try` ... `catch` 语句覆盖代码来处理潜在的资源泄漏。考虑：

```
void f(vector<int>& v, int s)
{
    vector<int> p(s);
    vector<int> q(s);
    // ...
}
```

这更好。更重要的是，这显然更好。资源（这里是自由存储区内存）由构造函数获取，并由匹配的析构函数释放。

当我们解决向量的内存泄漏问题时，我们实际上已经解决了这个特定的“异常问题”。该解决方案是通用的；它适用于各种资源：在管理资源的对象的构造函数中获取资源，并在匹配的析构函数中再次释放它。通常最好以这种方式处理的资源示例包括数据库锁、套接字和 I/O 缓冲区（iostreams 为你完成此操作）。这种技术通常用笨拙的短语“资源获取即初始化”来指代，缩写为 RAII。

考虑上面的示例。无论我们以何种方式离开 `f()`，`p` 和 `q` 的析构函数都会被适当调用；由于 `p` 和 `q` 不是指针，我们无法对它们进行赋值，`return` 语句不会阻止析构函数的调用，抛出异常也不会。这一一般规则成立：当执行线程离开作用域时，每个完全构造的对象和子对象的析构函数都会被调用。当构造函数完成时，对象被视为已构造。探索这两句话的详细含义可能会引起头痛，但它们只是意味着构造函数和析构函数会根据需要被调用。

特别是，当你在作用域内需要非恒定数量的存储时，请使用 `vector` 而不是显式的 `new` 和 `delete`。

## 19.5.3 保证

当我们无法将 `vector` 保留在单个作用域（及其子作用域）内时，我们可以做什么？例如：

```
vector<int>* make_vec()    // make a filled vector
{
    vector<int>* p = new vector<int>;    // we allocate on free store
    // ... fill the vector with data; this may throw an exception ...
    return p;
}
```

这是常见代码的一个示例：我们调用一个函数来构建复杂的数据结构，并将该数据结构作为结果返回。问题是，如果在“填充” `vector` 时抛出异常，`make_vec()` 会泄漏该 `vector`。一个不相关的问题是，如果函数成功，有人必须删除 `make_vec()` 返回的对象（参见 §17.4.6）。

我们可以添加一个 `try`-块来处理抛出的可能性：

```
vector<int>* make_vec()    // make a filled vector
{
    vector<int>* p = new vector<int>;    // we allocate on free store
    try {
        // fill the vector with data; this may throw an exception
        return p;
    }
    catch (...) {
        delete p; // do our local cleanup
        throw; // re-throw to allow our caller to deal with the fact
        // that some_function() couldn't do what was
        // required of it
    }
}
```

这个 `make_vec()` 函数说明了一种非常常见的错误处理风格：它尝试完成自己的工作，如果做不到，就会清理任何本地资源（这里是自由存储区上的 `vector`），并通过抛出异常来指示失败。在这里，抛出的异常是某个其他函数（`vector::at`）抛出的；`make_vec()` 只是使用 `throw;` 重新抛出它。这是一种简单有效的错误处理方法，可以系统地使用。

- 基本保证：`try` ... `catch` 代码的目的是确保 `make_vec()` 要么成功，要么抛出异常且不泄漏任何资源。这通常被称为基本保证。所有作为我们期望从异常抛出中恢复的程序一部分的代码都应提供基本保证。所有标准库代码都提供基本保证。

- 强保证：如果除了提供基本保证之外，函数还确保所有可观察值（非函数局部的所有值）在失败后与调用函数时相同，则该函数被认为提供强保证。强保证是编写函数时的理想：要么函数成功完成了所有要求的操作，要么除了抛出异常以指示失败外，什么都没有发生。

- 不抛出保证：除非我们能够在没有任何失败和抛出异常风险的情况下执行简单操作，否则我们将无法编写满足基本保证和强保证的代码。幸运的是，C++ 中几乎所有内置设施都提供不抛出保证；它们根本无法抛出。要避免抛出，只需避免使用 `throw` 本身、`new` 以及引用类型的 `dynamic_cast`（参见 §A.5.7）。

基本保证和强保证对于思考程序正确性最有用。RAII 对于以简单且高性能的方式实现按照这些理想编写的代码至关重要。有关更详细的信息，请参阅《C++ 程序设计语言》附录 E。

当然，我们应始终避免未定义（且通常是灾难性的）操作，例如解引用 `0`、除以 `0` 以及访问超出数组范围的元素。捕获异常不能使你免于违反基本语言规则。

