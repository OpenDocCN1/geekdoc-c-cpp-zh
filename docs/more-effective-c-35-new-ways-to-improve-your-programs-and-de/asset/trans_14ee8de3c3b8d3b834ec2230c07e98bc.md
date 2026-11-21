

我们有多大运气？矩阵计算领域的经验表明，胜算在我们这边。事实上，惰性求值正是APL之妙处所在。APL在20世纪60年代开发，供需要进行基于矩阵计算的人们交互式使用。APL运行在计算能力不如现在高端微波炉中芯片的计算机上，却似乎能够瞬间对大型矩阵进行加法、乘法甚至除法运算！它的诀窍就是惰性求值。这个诀窍通常很有效，因为APL用户对矩阵进行加法、乘法或除法，通常并非因为需要整个结果矩阵，而只是因为只需要其中的一小部分。APL采用惰性求值来推迟计算，直到确切知道结果矩阵的哪一部分被需要，然后只计算那一部分。在实践中，这使用户能够在底层机器对于采用急切求值的实现来说完全不足的环境中，*交互式*地执行计算密集型任务。如今机器更快了，但数据集更大，用户也更没耐心，因此许多当代矩阵库继续利用惰性求值。

公平地说，懒惰有时并不划算。如果m3以这种方式使用，

```
cout << m3; // print out all of m3
```

那就完蛋了，我们必须为m3计算一个完整的值。同样，如果m3依赖的某个矩阵即将被修改，我们必须立即采取行动：

```
m3 = m1 + m2; // remember that m3 is the
// sum of m1 and m2
m1 = m4; // now m3 is the sum of m2
// and the OLD value of m1!
```

在这里，我们必须做些什么，以确保对m1的赋值不会改变m3。在Matrix<int>赋值运算符内部，我们可以在更改m1之前计算m3的值，或者可以复制m1的旧值并使m3依赖于该值，但我们必须做些什么来保证m3在m1成为赋值目标后具有其应有的值。其他可能修改矩阵的函数必须以类似的方式处理。

由于需要存储值之间的依赖关系；维护可以存储值、依赖关系或两者结合的数据结构；以及重载赋值、复制和加法等运算符，数值领域的惰性求值需要大量工作。另一方面，它在程序运行期间通常能节省大量时间和空间，在许多应用中，这种回报足以轻易证明惰性求值所需的大量努力是合理的。

## 摘要

这四个例子表明，惰性求值在各种领域都可能很有用：避免不必要的对象复制，使用`operator[]`区分读取和写入，避免不必要的数据库读取，以及避免不必要的数值计算。尽管如此，它并不总是个好主意。就像如果你的父母总是检查你，拖延打扫家务不会为你省下任何工作一样，如果你的所有计算都是必要的，惰性求值也不会为你的程序省下任何工作。事实上，如果你的所有计算都是必不可少的，惰性求值可能会拖慢你并增加内存使用，因为除了要执行你希望避免的所有计算外，你还必须操作使惰性求值成为可能所需的花哨数据结构。只有当你的软件有合理的机会被要求执行可以避免的计算时，惰性求值才有用。

惰性求值与C++无关。该技术可以应用于任何编程语言，几种语言——尤其是APL、某些Lisp方言以及几乎所有数据流语言——都将这一理念作为语言的基本组成部分。然而，主流编程语言采用急切求值，而C++是主流语言。然而，C++特别适合作为用户实现惰性求值的载体，因为其对封装的支持使得可以在类中添加惰性求值，而该类的客户端不会知道已经这样做了。

再看一遍上述示例中使用的代码片段，你可以验证类接口没有提供任何关于类是使用急切求值还是惰性求值的提示。这意味着可以使用简单的急切求值策略实现一个类，但如果你的性能分析调查（参见项目16）显示该类的实现是性能瓶颈，你可以将其实现替换为基于惰性求值的实现。你的客户端看到的唯一变化（在重新编译或重新链接后）是性能的提升。这就是客户端喜欢的那种软件改进，它可以让你为自己懒惰而感到无比自豪。

## 项目18：分摊预期计算的成本。

在项目17中，我赞扬了懒惰的美德，即把事情拖延到尽可能晚，并解释了懒惰如何提高程序的效率。在这个项目中，我采取不同的立场。这里，懒惰没有立足之地。我现在鼓励你通过让软件做比要求的*更多*的事情来提高软件的性能。这个项目的哲学可能被称为_过度急切求值_：在被要求做事情*之前*就去做它们。

例如，考虑一个表示大型数值数据集合的类模板：

```
template<class NumericalType>
class DataCollection {
public:
    NumericalType min() const;
    NumericalType max() const;
    NumericalType avg() const;
    ...
};
```

假设min、max和avg函数返回集合的当前最小值、最大值和平均值，则有三种方法可以实现这些函数。使用急切求值，当调用min、max或avg时，我们会检查集合中的所有数据，并返回适当的值。使用惰性求值，我们会让函数返回可用于在实际使用函数返回值时确定适当值的数据结构。使用过度急切求值，我们会跟踪集合的运行最小值、最大值和平均值，因此当调用min、max或avg时，我们可以立即返回正确的值——不需要任何计算。如果min、max和avg被频繁调用，我们就能将跟踪集合最小值、最大值和平均值的成本分摊到对这些函数的所有调用上，每次调用的分摊成本将低于急切求值或惰性求值。

过度急切求值背后的想法是，如果你预期某个计算会被频繁请求，你可以通过设计数据结构来特别高效地处理请求，从而降低每次请求的平均成本。

做到这一点的最简单方法之一是缓存已经计算且可能再次需要的值。例如，假设你正在编写一个提供员工信息的程序，并且你预期会被频繁请求的信息之一是员工的隔间号。再假设员工信息存储在数据库中，但对于大多数应用程序，员工的隔间号无关紧要，因此数据库未针对查找它进行优化。为了避免你的专用应用程序通过反复查找员工隔间号而过度给数据库带来压力，你可以编写一个`findCubicleNumber`函数，该函数缓存它查找的隔间号。随后对已检索的隔间号的请求可以通过查询缓存而不是查询数据库来满足。

以下是实现findCubicleNumber的一种方法：它使用标准模板库（STL，参见项目35）中的map对象作为本地缓存：

```
int findCubicleNumber(const string& employeeName)
{
   // define a static map to hold (employee name, cubicle number)
   // pairs. This map is the local cache.
   typedef map<string, int> CubicleMap;
   static CubicleMap cubes;

   // try to find an entry for employeeName in the cache;
   // the STL iterator "it" will then point to the found
   // entry, if there is one (see Item 35 for details
   CubicleMap::iterator it = cubes.find(employeeName);

   // "it's value will be cubes.end() if no entry was
   // found (this is standard STL behavior). If this is
   // the case, consult the database for the cubicle
   // number, then add it to the cache
   if (it == cubes.end()) {
      int cubicle
         = the result of looking up employeeName's cubicle
           number in the database;

      cubes[employeeName] = cubicle; // add the pair
                                     // (employeeName, cubicle)
                                     // to the cache

      return cubicle;
   }
   else { // "it" points to the correct cache entry, which is a
          // (employee name, cubicle number) pair. We want only
          // the second component of this pair, and the member
          // "second" will give it to us
      return (*it).second;
   }
}
```

尽量不要陷入STL代码的细节中（阅读项目35后会更清晰）。相反，应关注该函数所体现的一般策略。该策略是使用本地缓存，用内存中数据结构中相对廉价的查找来替代相对昂贵的数据库查询。只要我们假设隔间号会被频繁请求多次是正确的，在findCubicleNumber中使用缓存应该能降低返回员工隔间号的平均成本。

