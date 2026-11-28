

程序的输出如下：

```
[nico, josuttis, 42]
```

这里，使用了在第 7.9.2 节（第 364 页）中介绍的 hash_val() 便捷函数，用于处理任意数量的不同类型的元素。

可以看出，等价函数不一定非要计算与哈希函数相同的值。但是，按目前编写的方式，应当保证根据等价标准相等的值产生相同的哈希值（在此假设客户编号唯一，这间接地成立）。

如果不指定等价函数，custset 的声明将是：

```
std::unordered_set<Customer,CustomerHash> custset;
```

并且将使用 operator == 作为等价标准，而你需要为 Customers 自行定义它。

你也可以使用普通函数作为哈希函数。但在这种情况下，你必须将函数作为构造函数参数传递，这意味着你还必须传递初始桶数，并将相应的函数指针指定为第二个模板参数（详情见第 7.9.2 节，第 363 页）。

## 将 Lambda 用作哈希函数和等价标准

你甚至可以使用 lambda 来指定哈希函数和/或等价标准。例如：

```
// cont/hashfunc2.cpp

#include <string>
#include <iostream>
#include <unordered_set>
#include "hashval.hpp"
#include "print.hpp"
using namespace std;

class Customer {
private:
    string fname;
    string lname;
    long no;
public:
    Customer (const string& fn, const string& ln, long n)
     : fname(fn), lname(ln), no(n) {
    }
    string firstname() const {
        return fname;
    };
    string lastname() const {
        return lname;
    };
    long number() const {
        return no;
    };
    friend ostream& operator << (ostream& strm, const Customer& c) {
        return strm << "[" << c.fname << "," << c.lname << ","
            << c.no << "]";
    };
};

int main()
{
    // lambda for user-defined hash function
    auto hash = [] (const Customer& c) {
        return hash_val(c.firstname(), c.lastname(), c.number());
    };

    // lambda for user-defined equality criterion
    auto eq = [] (const Customer& c1, Customer& c2) {
        return c1.number() == c2.number();
    };

    // create unordered set with user-defined behavior
    unordered_set<Customer,
                  decltype(hash), decltype(eq)> cset(10, hash, eq);

    cset.insert(Customer("nico", "josuttis", 42));
    PRINT_ELEMENTS(cset);
}
```

请注意，必须使用 decltype 获取 lambda 的类型，才能将其作为模板参数传递给无序容器的声明。原因是对于 lambda，未定义默认构造函数和赋值运算符。因此，你还必须将 lambda 传递给构造函数。这只能作为第二个和第三个参数进行。因此，在这种情况下，你必须指定初始桶大小 10。

## 使用桶接口的示例

以下示例演示了用于检查无序容器内部状态的桶接口的应用（参见第 7.9.4 节，第 374 页）。在 PrintHashTableState() 中，将打印整个状态，包括无序容器的详细布局：

```
// cont/buckets.hpp
#include <iostream>
#include <iomanip>
#include <utility>
#include <iterator>
#include <typeinfo>

//generic output for pairs (map elements)
template <typename T1, typename T2>
std::ostream& operator << (std::ostream& strm, const std::pair<T1,T2>& p)
{
    return strm << "[" << p.first << "," << p.second << "]";
}

template <typename T>
void printHashTableState (const T& cont)
{
    // basic layout data:
    std::cout << "size:            " << cont.size() << "\n";
    std::cout << "buckets:         " << cont.bucket_count() << "\n";
    std::cout << "load factor:     " << cont.load_factor() << "\n";
    std::cout << "max load factor: " << cont.max_load_factor() << "\n";

    // iterator category:
    if (typeid(typename std::iterator_traits
               <typename T::iterator>::iterator_category)
       == typeid(std::bidirectional_iterator_tag)) {
        std::cout << "chaining style:  doubly-linked" << "\n";
    }
    else {
        std::cout << "chaining style:  singly-linked" << "\n";
    }

    // elements per bucket:
    std::cout << "data: " << "\n";
    for (auto idx=0; idx != cont.bucket_count(); ++idx) {
        std::cout << " b[" << idx << "]";
        for (auto pos=cont.begin(idx); pos != cont.end(idx); ++pos) {
            std::cout << *pos << " ";
        }
        std::cout << "\n";
    }
    std::cout << std::endl;
}
```

例如，你可以使用此头文件来打印无序集合的内部布局：

```
// cont/unordinspect1.cpp
#include <unordered_set>
#include <iostream>
#include "buckets.hpp"

int main()
{
    // create and initialize an unordered set
    std::unordered_set<int> intset = { 1,2,3,5,7,11,13,17,19 };
    printHashTableState(intset);

    // insert some additional values (might cause rehashing)
    intset.insert({-7,17,33,4});
    printHashTableState(intset);
}
```

比较 printHashTableState() 的第一次和第二次调用，程序可能会有以下输出（详细信息取决于所用标准库的具体布局和再哈希策略）：

```
size:		9
buckets:		11
load factor:	0.818182
max load factor: 1
chaining style: singly-linked
data:
b[0]:
b[1]: 11
b[2]: 1
b[3]: 13 2
b[4]:
b[5]: 3
b[6]:
b[7]: 5
b[8]:
b[9]: 7
b[10]:
```

```
size:		22
buckets:		23
load factor:	0.521739
max load factor: 1
chaining style: singly-linked
data:
b[0]:
b[1]: 1
b[2]: 2
b[3]: 3
b[4]: 4
b[5]: 5 -7
b[6]:
b[7]: 7
b[8]:
b[9]:
b[10]: 33
b[11]: 11
b[12]: 13
b[13]:
b[14]:
b[15]: 17
b[16]: 19
b[17]:
b[18]:
b[19]:
b[20]:
b[21]:
b[22]:
```

作为桶接口应用的另一个示例，以下程序创建了一个将字符串值映射到其他字符串值的字典（将此示例与第 7.8.5 节（第 348 页）中针对映射的相应版本进行比较）：

```
// cont/wordmultimap1.cpp
#include <unordered_map>
#include <string>
#include <iostream>
#include <utility>
#include "buckets.hpp"

using namespace std;

int main()
{
    // create and initialize an unordered multimap as dictionary
    std::unordered_multimap<string,string> dict = {
        {"day","Tag"},
        {"strange","fremd"},
        {"car","Auto"},
        {"smart","elegant"},
        {"trait","Merkmal"},
        {"strange","seltsam"}
    };
    printHashTableState(dict);

    // insert some additional values (might cause rehashing)
    dict.insert({{"smart","raffiniert"},
                 {"smart","klug"},
                 {"clever","raffiniert"}
                });
    printHashTableState(dict);

    // modify maximum load factor (might cause rehashing)
    dict.max_load_factor(0.7);
    printHashTableState(dict);
}
```

同样，此程序的输出取决于具体实现。例如，此程序的输出可能如下（稍作修改以适应页面宽度）：

```
size:  6
buckets:  7
current load factor:  0.867143
max load factor:  1
chaining style:  singly-linked
data:
b[0]:  [day,Tag]
b[1]:  [car,Auto]
b[2]:
b[3]:  [smart,elegant]
b[4]:
b[5]:  [trait,Merkmal]  [car,Auto]
b[6]:  [strange,fremd] [strange,seltsam]
```

```
size:  9
buckets:  11
current load factor:  0.818182
max load factor:  1
chaining style:  singly-linked
data:
b[0]:  [smart,elegant]
b[1]:  [smart,raffiniert]
b[2]:  [smart,klug]
b[3]:
b[4]:
b[5]:
b[6]:  [clever,raffiniert]
b[7]:  [strange,fremd] [strange,seltsam]
b[8]:
b[9]:  [trait,Merkmal]  [car,Auto]
b[10]:  [day,Tag]
```

```
size:  9
buckets:  17
current load factor:  0.529412
max load factor:  0.7
chaining style:  singly-linked
data:
b[0]:
b[1]:
b[2]:
b[3]:
b[4]:  [car,Auto]
b[5]:  [smart,elegant] [smart,raffiniert] [smart,klug]
b[6]:
b[7]:
b[8]:  [day,Tag]
b[9]:  [clever,raffiniert]
b[10]:  [trait,Merkmal]
b[11]:  [trait,Merkmal]
b[12]:
b[13]:
b[14]:
b[15]:  [strange,fremd] [strange,seltsam]
b[16]:
```

而在另一个平台上，此程序的输出可能如下（同样，稍作修改以适应页面宽度）：

```
size:  6
buckets:  11
current load factor:  0.545455
max load factor:  1
chaining style:  singly-linked
data:
b[0]:
b[1]:
b[2]:  [trait,Merkmal]
b[3]:  [day,Tag] [car,Auto]
b[4]:
b[5]:
b[6]:
b[7]:
b[8]:  [smart,elegant]
b[9]:  [strange,seltsam] [strange,fremd]
b[10]:
```

```
size:  9
buckets:  11
current load factor:  0.818182
max load factor:  1
chaining style:  singly-linked
data:
b[0]:
b[1]:
b[2]:  [trait,Merkmal] [clever,raffiniert]
b[3]:
b[4]:  [car,Auto] [day,Tag]
b[5]:
b[6]:
b[7]:
b[8]:  [smart,elegant] [smart,elegant] [smart,raffiniert] [smart,klug]
b[9]:  [strange,seltsam] [strange,fremd]
b[10]:
```

```
size:  9
buckets:  13
current load factor:  0.692308
max load factor:  0.7
chaining style:  singly-linked
data:
b[0]:
b[1]:  [day,Tag]
b[2]:
b[3]:  [smart,elegant] [smart,raffiniert] [smart,klug]
b[4]:  [car,Auto]
b[5]:
b[6]:
b[7]:
b[8]:
b[9]:  [clever,raffiniert]
b[10]:  [strange,seltsam] [strange,fremd]
b[11]:  [trait,Merkmal] [clever,raffiniert]
```

请注意，在任何情况下，再哈希都会保留等价元素的相对顺序。但是，等价元素的顺序可能与其插入顺序不一致。

