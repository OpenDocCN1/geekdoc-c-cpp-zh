

```
void move(Point to);
void draw() const;
void rotate(int);
void add_eye(Shape* s) { eyes.push_back(s); }
void set_mouth(Shape* s);
virtual void wink(int i); // wink eye number i
// ...
private:
vector<Shape*> eyes; // usually two eyes
Shape* mouth;
};
```

push_back() 成员函数将其参数添加到 vector（这里是 eyes）中，使该 vector 的大小增加一。

现在可以通过调用 Smiley 的基类和成员 draw() 来定义 Smiley::draw()：

```
void Smiley::draw()
{
Circle::draw();
for (auto p : eyes)
p->draw();
mouth->draw();
}
```

请注意 Smiley 将眼睛保存在标准库 vector 中并在其析构函数中删除它们的方式。Shape 的析构函数是虚函数，而 Smiley 的析构函数覆盖了它。虚析构函数对于抽象类至关重要，因为派生类的对象通常通过其抽象基类提供的接口进行操作。特别是，它可能通过指向基类的指针被删除。此时，虚函数调用机制确保调用正确的析构函数。该析构函数随后隐式调用其基类和成员的析构函数。

在这个简化示例中，程序员的任务是将眼睛和嘴巴适当地放置在代表面部的圆形内。

通过派生定义新类时，可以添加数据成员、操作或两者兼有。这提供了很大的灵活性，但也带来相应的混淆和设计不佳的机会。参见第 21 章。类层次结构提供两种好处：

- 接口继承：只要需要基类对象的地方，就可以使用派生类对象。也就是说，基类充当派生类的接口。Container 和 Shape 类就是示例。此类类通常是抽象类。
- 实现继承：基类提供函数或数据，以简化派生类的实现。Smiley 对 Circle 构造函数和 Circle::draw() 的使用就是示例。此类基类通常具有数据成员和构造函数。

具体类——尤其是表示较小的类——很像内置类型：我们将它们定义为局部变量，使用名称访问它们，复制它们等等。类层次结构中的类则不同：我们倾向于使用 new 在自由存储区上分配它们，并通过指针或引用访问它们。例如，考虑一个从输入流读取描述形状的数据并构造相应 **Shape** 对象的函数：

```
enum class Kind { circle, triangle, smiley };

Shape* read_shape(istream& is)    // read shape descriptions from input stream is
{
    // ... read shape header from is and find its Kind k ...
    switch (k) {
    case Kind::circle:
        // read circle data (Point,int) into p and r
        return new Circle(p,r);
    case Kind::triangle:
        // read triangle data (Point,Point,Point) into p1, p2, and p3
        return new Triangle(p1,p2,p3);
    case Kind::smiley:
        // read smiley data (Point,int,Shape,Shape,Shape) into p, r, e1, e2, and m
        Smiley* ps = new Smiley(p,r);
        ps->add_eye(e1);
        ps->add_eye(e2);
        ps->set_mouth(m);
        return ps;
    }
}
```

程序可以这样使用该形状读取器：

```
void user()
{
    std::vector<Shape*> v;
    while (cin)
        v.push_back(read_shape(cin));
    draw_all(v);        // call draw() for each element
    rotate_all(v,45);   // call rotate(45) for each element
    for (auto p : v) delete p;    // remember to delete elements
}
```

显然，该示例是简化的——尤其是在错误处理方面——但它生动地说明了 user() 完全不知道它操作的是哪种形状。user() 代码可以编译一次，之后可用于程序中添加的新 Shapes。请注意，user() 外部没有指向形状的指针，因此 user() 负责释放它们。这是通过 delete 运算符完成的，并且关键地依赖于 Shape 的虚析构函数。由于该析构函数是虚函数，delete 会调用最派生类的析构函数。这至关重要，因为派生类可能已获取各种资源（例如文件句柄、锁和输出流），这些资源需要被释放。在这种情况下，Smiley 会删除其眼睛和嘴巴对象。

有经验的程序员会注意到，我留下了两个明显的错误机会：
- 用户可能未能删除 read_shape() 返回的指针。
- Shape 指针容器的所有者可能不会删除所指向的对象。

从这个意义上说，返回指向在自由存储区上分配的对象的指针的函数是危险的。

解决这两个问题的一个方案是返回标准库 `unique_ptr`（§5.2.1），而不是“裸指针”，并在容器中存储 `unique_ptrs`：

```
unique_ptr<Shape> read_shape(istream& is) // read shape descriptions from input stream is
{
    // read shape header from is and find its Kind k

    switch (k) {
    case Kind::circle:
        // read circle data (Point,int) into p and r
        return unique_ptr<Shape>(new Circle(p,r));    // §5.2.1
    // ...
    }
}

void user()
{
    vector<unique_ptr<Shape>> v;
    while (cin)
        v.push_back(read_shape(cin));
    draw_all(v);        // call draw() for each element
    rotate_all(v,45);   // call rotate(45) for each element
} // all Shapes implicitly destroyed
```

现在该对象由 `unique_ptr` 拥有，当不再需要该对象时（即当其 `unique_ptr` 离开作用域时），它会 `delete` 该对象。

为了使 `user()` 的 `unique_ptr` 版本能够工作，我们需要接受 `vector<unique_ptr<Shape>>` 的 `draw_all()` 和 `rotate_all()` 版本。编写许多这样的 `_all()` 函数可能会变得乏味，因此 §3.4.3 展示了一种替代方案。

### 3.3 复制和移动

默认情况下，对象可以被复制。这对用户定义类型的对象和内置类型的对象都适用。复制的默认含义是成员复制：复制每个成员。例如，使用 §3.2.1.1 中的 `complex`：

```
void test(complex z1)
{
    complex z2 (z1);    // copy initialization
    complex z3;
    z3 = z2;             // copy assignment
    // ...
}
```

现在 `z1`、`z2` 和 `z3` 具有相同的值，因为赋值和初始化都复制了两个成员。

当我们设计类时，必须始终考虑对象是否可能被复制以及如何复制。对于某些具体类型，成员复制通常正是复制的正确语义。对于某些复杂的具体类型，例如 `Vector`，成员复制不是复制的正确语义，而对于抽象类型几乎从来都不是。

### 3.3.1 复制容器

当类是一个 *资源句柄* 时，即它负责通过指针访问的对象，默认的成员复制通常会导致灾难。成员复制将违反资源句柄的不变式（§2.4.3.2）。例如，默认复制会留下一个 **Vector** 的副本，该副本引用与原始对象相同的元素：

```
void bad_copy(Vector v1)
{
    Vector v2 = v1;      // copy v1’s representation into v2
    v1[0] = 2;           // v2[0] is now also 2!
    v2[1] = 3;           // v1[1] is now also 3!
}
```

假设 **v1** 有四个元素，结果可以图形化表示如下：

![](img/998771956065977f4779cce408a47b13_87_0.png)

![](img/998771956065977f4779cce408a47b13_87_1.png)

幸运的是，**Vector** 具有析构函数这一事实是一个强烈的提示，表明默认（成员）复制语义是错误的，编译器至少应该对此示例发出警告（§17.6）。我们需要定义更好的复制语义。

类对象的复制由两个成员定义：*复制构造函数* 和 *复制赋值*：

```
class Vector {
private:
    double* elem; // elem points to an array of sz doubles
    int sz;
public:
    Vector(int s);                          // constructor: establish invariant, acquire resources
    ~Vector() { delete[] elem; }            // destructor: release resources

    Vector(const Vector& a);                // copy constructor
    Vector& operator=(const Vector& a);     // copy assignment

    double& operator[](int i);
    const double& operator[](int i) const;

    int size() const;
};
```

**Vector** 的合适复制构造函数定义会分配所需元素数量的空间，然后将元素复制到其中，因此在复制后，每个 **Vector** 都有其自身的元素副本：

