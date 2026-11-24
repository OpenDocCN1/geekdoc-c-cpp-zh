

## 17.9 指针和引用

```cpp
Link* add(Link* p, Link* n) // insert n after p; return n
{
    // much like insert (see exercise 11)
}
```

```cpp
Link* erase(Link* p) // remove *p from list; return p's successor
{
    if (p==0) return 0;
    if (p->succ) p->succ->prev = p->prev;
    if (p->prev) p->prev->succ = p->succ;
    return p->succ;
}
```

```cpp
Link* find(Link* p, const string& s) // find s in list;
    // return 0 for "not found"
{
    while(p) {
        if (p->value == s) return p;
        p = p->succ;
    }
    return 0;
}
```

```cpp
Link* advance(Link* p, int n) // move n positions in list
    // return 0 for "not found"
    // positive n moves forward, negative backward
{
    if (p==0) return 0;
    if (0<n) {
        while (n--) {
            if (p->succ == 0) return 0;
            p = p->succ;
        }
    }
    if (n<0) {
        while (n++) {
            if (p->prev == 0) return 0;
            p = p->prev;
        }
    }
    return p;
}
```

注意后缀 `n++` 的用法。这种递增形式（“后置递增”）以递增前的值作为其值。

### 17.9.5 列表用法

作为一个小练习，让我们构建两个列表：

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = insert(norse_gods,new Link("Odin"));
norse_gods = insert(norse_gods,new Link("Zeus"));
norse_gods = insert(norse_gods,new Link("Freia"));

Link* greek_gods = new Link("Hera");
greek_gods = insert(greek_gods,new Link("Athena"));
greek_gods = insert(greek_gods,new Link("Mars"));
greek_gods = insert(greek_gods,new Link("Poseidon"));
```

“不幸的是，”我们犯了几个错误：宙斯是希腊神，而不是北欧神，而战争神是阿瑞斯，而不是马尔斯（马尔斯是他的拉丁/罗马名字）。我们可以修复这个问题：

```cpp
Link* p = find(greek_gods, "Mars");
if (p) p->value = "Ares";
```

注意我们对 find() 返回 0 保持谨慎。我们认为这种情况不会发生（毕竟，我们刚刚将马尔斯插入了 greek_gods），但在实际示例中，有人可能会更改该代码。

同样，我们可以将宙斯移到他正确的神谱中：

```cpp
Link* p = find(norse_gods,"Zeus");
if (p) {
    if (p==norse_gods) norse_gods = p->succ;
    erase(p);
    greek_gods = insert(greek_gods,p);
}
```

顺便修正了第二个错误：当我们在第一个希腊神之前插入宙斯时，需要让 greek_gods 指向宙斯的链接。指针非常有用且灵活，但也很微妙。

最后，让我们打印出这些列表：

```cpp
void print_all(Link* p)
{
    cout << "{ ";
    while (p) {
        cout << p->value;
        if (p=p->succ) cout << ", ";
    }
    cout << " }";
}

print_all(norse_gods);
cout << "\n";

print_all(greek_gods);
cout << "\n";
```

这应该给出

```
{ Freia, Odin, Thor }
{ Zeus, Poseidon, Ares, Athena, Hera }
```

## 17.10 this 指针

请注意，我们的每个列表函数都将 Link* 作为其第一个参数并访问该对象中的数据。这正是我们通常将其设为成员函数的那种函数。我们能否通过将操作设为成员来简化 Link（或链接的使用）？我们是否可以将指针设为私有，这样只有成员函数才能访问它们？我们可以：

```cpp
class Link {
public:
    string value;

Link(const string& v, Link* p = 0, Link* s = 0)
: value(v), prev(p), succ(s) { }

Link* insert(Link* n); // insert n before this object
Link* add(Link* n); // insert n after this object
Link* erase(); // remove this object from list
Link* find(const string& s); // find s in list
const Link* find(const string& s) const; // find s in list

Link* advance(int n) const; // move n positions in list

Link* next() const { return succ; }
Link* previous() const { return prev; }

private:
Link* prev;
Link* succ;
};
```

这看起来很有希望。我们将不改变 Link 状态的操作定义为 const 成员函数。我们添加了（非修改性的）next() 和 previous() 函数，以便用户可以遍历列表（Link 列表）—— 现在禁止直接访问 succ 和 prev，因此需要这些函数。我们将 value 保留为公共成员，因为（到目前为止）我们没有理由不这样做；它只是“数据”。

现在让我们尝试通过复制我们之前的全局 insert() 并适当修改它来实现 Link::insert()：

```cpp
Link* Link::insert(Link* n) // insert n before p; return n
{
Link* p = this; // pointer to this object
if (n==0) return p; // nothing to insert
if (p==0) return n; // nothing to insert into
n->succ = p; // p comes after n
if (p->prev) p->prev->succ = n;
n->prev = p->prev; // p’s predecessor becomes n’s predecessor
p->prev = n; // n becomes p’s predecessor
return n;
}
```

但是，我们如何获得调用 Link::insert() 的对象的指针呢？没有语言的帮助，我们做不到。然而，在每个成员函数中，标识符 this 是一个指针，指向调用该成员函数的对象。或者，我们可以简单地使用 this 而不是 p：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_633_0.png)

```cpp
Link* Link::insert(Link* n) // insert n before this object; return n
{
if (n==0) return this;
if (this==0) return n;
n->succ = this; // this object comes after n
if (this->prev) this->prev->succ = n;
n->prev = this->prev; // this object's predecessor
this->prev = n; // n becomes this object's predecessor
return n;
}
```

这有点冗长，但我们不需要提及 this 来访问成员，因此可以缩写：

```cpp
Link* Link::insert(Link* n) // insert n before this object; return n
{
if (n==0) return this;
if (this==0) return n;
n->succ = this; // this object comes after n
if (prev) prev->succ = n;
n->prev = prev; // this object's predecessor becomes n's predecessor
prev = n; // n becomes this object's predecessor
return n;
}
```

换句话说，每次访问成员时，我们都隐式地使用了 this 指针——指向当前对象的指针。只有在需要引用整个对象时，才需要显式提及它。

请注意，this 有特定含义：它指向调用成员函数的对象。它不指向任何旧对象。编译器确保我们不会在成员函数中更改 this 的值。例如：

```cpp
struct S {
// ...
void mutate(S* p)
{
this = p; // error: "this" is immutable
// ...
}
};
```

### 17.10.1 更多链接用法

解决了实现问题后，我们可以看到使用现在的样子：

```cpp
Link* norse_gods = new Link("Thor");
norse_gods = norse_gods->insert(new Link("Odin"));
norse_gods = norse_gods->insert(new Link("Zeus"));
norse_gods = norse_gods->insert(new Link("Freia"));

Link* greek_gods = new Link("Hera");
greek_gods = greek_gods->insert(new Link("Athena"));
greek_gods = greek_gods->insert(new Link("Mars"));
greek_gods = greek_gods->insert(new Link("Poseidon"));
```

这与之前非常相似。与之前一样，我们纠正我们的“错误”。纠正战争神的名字：

```cpp
Link* p = greek_gods->find("Mars");
if (p) p->value = "Ares";
```

将宙斯移到他正确的神谱中：

```cpp
Link* p2 = norse_gods->find("Zeus");
if (p2) {
    if (p2==norse_gods) norse_gods = p2->next();
    p2->erase();
    greek_gods = greek_gods->insert(p2);
}
```

最后，让我们打印出这些列表：

```cpp
void print_all(Link* p)
{
    cout << "\n";
    while (p) {
        cout << p->value;
        if (p=p->next()) cout << ", ";
    }
    cout << "\n";
}
```

```cpp
print_all(norse_gods);
cout << "\n";
print_all(greek_gods);
cout << "\n";
```

这应该再次给出

```
{ Freia, Odin, Thor }
{ Zeus, Poseidon, Ares, Athena, Hera }
```

那么，你更喜欢哪个版本：insert() 等为成员函数的版本，还是它们为独立函数的版本？在这种情况下，差异不大，但请参见 §9.7.5。

这里要注意的一件事是，我们仍然没有列表类，只有链接类。这迫使我们不断担心哪个指针是指向第一个元素的指针。我们可以做得更好——通过定义一个 List 类——但此处展示的设计非常常见。标准库列表将在 §20.4 中介绍。

## 练习

此练习分为两部分。第一部分练习/构建你对自由存储分配数组的理解，并对比数组与向量：

- 1. 使用 new 在自由存储上分配一个包含十个 int 的数组。
- 2. 将这十个 int 的值打印到 cout。
- 3. 释放该数组（使用 delete[]）。
- 4. 编写一个函数 print_array10(ostream& os, int* a)，将 a 的值（假设有十个元素）打印到 os。
- 5. 在自由存储上分配一个包含十个 int 的数组；用值 100、101、102 等初始化它；并打印出其值。
- 6. 在自由存储上分配一个包含 11 个 int 的数组；用值 100、101、102 等初始化它；并打印出其值。
- 7. 编写一个函数 print_array(ostream& os, int* a, int n)，将 a 的值（假设有 n 个元素）打印到 os。
- 8. 在自由存储上分配一个包含 20 个 int 的数组；用值 100、101、102 等初始化它；并打印出其值。
- 9. 你记得删除数组了吗？（如果没有，请执行。）
- 10. 使用 vector 而不是数组，使用 print_vector() 而不是 print_array() 来执行 5、6 和 8。

