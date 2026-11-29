

```cpp
PRINT_ELEMENTS(coll);

// insert some additional elements
// might cause rehashing and create different order
coll.insert({-7, 17, 33, -11, 17, 19, 1, 13});
PRINT_ELEMENTS(coll);

// remove element with specific value
coll.erase(33);

// insert sum of all existing values
coll.insert(accumulate(coll.begin(), coll.end(), 0));
PRINT_ELEMENTS(coll);

// check if value 19 is in the set
if (coll.find(19) == coll.end()) {
    cout << "19 is available" << endl;
}

// remove all negative values
unordered_set<int>::iterator pos;
for (pos = coll.begin(); pos != coll.end(); ) {
    if (*pos < 0) {
        pos = coll.erase(pos);
    }
    else {
        ++pos;
    }
}
PRINT_ELEMENTS(coll);
}
```

只要你只插入、删除和查找特定值的元素，无序容器就能提供最佳的运行时行为，因为所有这些操作都具有摊销常数复杂度。但是，你不能对元素的顺序做任何假设。例如，程序可能有以下输出：

```
77 11 1 13 2 3 5 7 17 7 19
-11 2 3 -7 5 7 77 33 11 13 17 19
-11 1 2 3 -7 5 7 77 11 13 17 19 137
19 is available
1 2 3 5 7 77 11 13 17 19 137
```

对于其他任何情况——例如，累加容器中的值或查找并删除所有负值——你都需要遍历所有元素（可以直接使用迭代器，也可以间接使用基于范围的 for 循环）。

使用无序多重集而不是无序集时，允许重复元素。例如，以下程序：

```cpp
// cont/unorderedmultiset.cpp
#include <unordered_set>
#include "print.hpp"
using namespace std;

int main()
{
    // create and initialize, expand, and print unordered multiset
    unordered_multiset<int> coll = { 1, 2, 3, 5, 7, 11, 13, 17, 19, 77 };
    coll.insert({-7, 17, 33, -11, 17, 19, 1, 13});
    PRINT_ELEMENTS(coll);

    // remove all elements with specific value
    coll.erase(17);

    // remove one of the elements with specific value
    auto pos = coll.find(13);
    if (pos != coll.end()) {
        coll.erase(pos);
    }
    PRINT_ELEMENTS(coll);
}
```

可能有以下输出：

```
33 19 19 17 17 17 77 11 7 -7 5 3 13 13 2 -11 1 1
33 19 19 77 11 7 -7 5 3 13 2 -11 1 1
```

## 提供自定义哈希函数和等价准则的示例

以下示例展示了如何为类型 Customer 定义和指定哈希函数和等价准则，该类型用作无序集的元素类型：

```cpp
// cont/hashfunc1.cpp
#include <unordered_set>
#include <string>
#include <iostream>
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
        : fname(fn), lname(ln), no(n) {}
    friend ostream& operator << (ostream& strm, const Customer& c) {
        return strm << "[" << c.fname << "," << c.lname << ","
            << c.no << "]";
    }
    friend class CustomerHash;
    friend class CustomerEqual;
};

class CustomerHash
{
public:
    std::size_t operator() (const Customer& c) const {
        return hash_val(c.fname, c.lname, c.no);
    }
};

class CustomerEqual
{
public:
    bool operator() (const Customer& c1, Customer& c2) const {
        return c1.no == c2.no;
    }
};

int main()
{
    // unordered set with own hash function and equivalence criterion
    unordered_set<Customer, CustomerHash, CustomerEqual> custset;
    custset.insert(Customer("nico", "josuttis", 42));
    PRINT_ELEMENTS(custset);
}
```

程序有以下输出：

[nico, josuttis, 42]

这里使用了在第 7.9.2 节（第 364 页）中介绍的用于不同类型任意数量元素的 hash_val() 便捷函数。

如你所见，等价函数不一定需要与哈希函数计算相同的值。但是，按此编写时，应保证根据等价准则相等的值产生相同的哈希值（在此示例中，假设客户编号唯一，这间接成立）。

如果不指定等价函数，custset 的声明将是：`std::unordered_set<Customer, CustomerHash> custset;`

并且将使用 operator == 作为等价准则，你需要为 Customers 自行定义它。

你也可以使用普通函数作为哈希函数。但是在这种情况下，你需要将函数作为构造函数参数传递，这意味着你还需要传递初始桶数，并将相应的函数指针作为第二个模板参数指定（详情见第 7.9.2 节，第 363 页）。

## 将 Lambda 用作哈希函数和等价准则

你甚至可以使用 lambda 来指定哈希函数和/或等价准则。例如：

```cpp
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
    }
    string lastname() const {
        return lname;
    }
    long number() const {
        return no;
    }
    friend ostream& operator << (ostream& strm, const Customer& c) {
        return strm << "[" << c.fname << "," << c.lname << ","
                    << c.no << "]";
    }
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
                  decltype(hash), decltype(eq)> custset(10, hash, eq);
    custset.insert(Customer("nico", "josuttis", 42));
    PRINT_ELEMENTS(custset);
}
```

请注意，你必须使用 decltype 来获取 lambda 的类型，以便能够将其作为模板参数传递给无序容器的声明。原因是对于 lambda，未定义默认构造函数和赋值运算符。因此，你还需要将 lambda 传递给构造函数。这只能作为第二个和第三个参数进行。因此，在这种情况下，你必须指定初始桶大小 10。

## 使用桶接口的示例

以下示例演示了用于检查无序容器内部状态的桶接口的应用（参见第 7.9.4 节，第 374 页）。在 printHashTableState() 中，将打印整个状态，包括无序容器的详细布局：

```cpp
// cont/buckets.hpp
#include <iostream>
#include <iomanip>
#include <utility>
#include <iterator>
#include <typeinfo>

// generic output for pairs (map elements)
template <typename T1, typename T2>
std::ostream& operator << (std::ostream& strm, const std::pair<T1, T2>& p)
{
    return strm << "[" << p.first << "," << p.second << "]";
}

template <typename T>
void printHashTableState (const T& cont)
{
    // basic layout data:
    std::cout << "size:     " << cont.size() << "\n";
    std::cout << "buckets:  " << cont.bucket_count() << "\n";
    std::cout << "load factor: " << cont.load_factor() << "\n";
    std::cout << "max load factor: " << cont.max_load_factor() << "\n";

    // iterator category:
    if (typeid(typename std::iterator_traits<typename T::iterator>::iterator_category)
        == typeid(std::bidirectional_iterator_tag)) {
        std::cout << "chaining style: doubly-linked" << "\n";
    }
    else {
        std::cout << "chaining style: singly-linked" << "\n";
    }

    // elements per bucket:
    std::cout << "data: " << "\n";
    for (auto idx = 0; idx != cont.bucket_count(); ++idx) {
        std::cout << "[" << setw(2) << idx << "] ";
        for (auto pos = cont.begin(idx); pos != cont.end(idx); ++pos) {
            std::cout << *pos << " ";
        }
        std::cout << "\n";
    }
    std::cout << std::endl;
}
```

