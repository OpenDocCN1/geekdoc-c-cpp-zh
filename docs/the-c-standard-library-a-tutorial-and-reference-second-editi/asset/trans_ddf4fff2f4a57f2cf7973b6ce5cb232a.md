

与所有序列容器一样，元素的类型作为第一个模板参数传递。可选的第二个模板参数是内存模型，默认情况下为allocator（参见第19章）。

## 7.4.1 Abilities of Deques

The abilities of deques differ from those of vectors as follows:

- Inserting and removing elements is fast at both the beginning and the end (for vectors, it is fast only at the end). These operations are done in amortized constant time.
- The internal structure has one more indirection to access the elements, so with deques, element access and iterator movement are usually a bit slower.
- Iterators must be smart pointers of a special type rather than ordinary pointers because they must jump between different blocks.
- In systems that have size limitations for blocks of memory (for example, some PC systems), a deque might contain more elements because it uses more than one block of memory. Thus, max_size() might be larger for deques.
- Deques provide no support to control the capacity and the moment of reallocation. In particular, any insertion or deletion of elements other than at the beginning or end invalidates all pointers, references, and iterators that refer to elements of the deque. However, reallocation may perform better than for vectors because according to their typical internal structure, deques don't have to copy all elements on reallocation.
- Blocks of memory might get freed when they are no longer used, so the memory size of a deque might shrink (however, whether and how this happens is implementation specific).

The following features of vectors apply also to deques:

- Inserting and deleting elements in the middle is relatively slow because all elements up to either end may be moved to make room or to fill a gap.
- Iterators are random-access iterators.

In summary, you should prefer a deque if the following are true:

- You insert and remove elements at both ends (this is the classic case for a queue).
- You don't refer to elements of the container.
- It is important that the container frees memory when it is no longer used (however, the standard does not guarantee that this happens).

The interface of vectors and deques is almost the same, so trying both is very easy when no special feature of a vector or a deque is necessary.

## 7.4.2 Deque Operations

Tables 7.16 through 7.18 list all operations provided for deques.8

### Table 7.16. Constructors and Destructor of Deques

| Operation | Effect |
| :--- | :--- |
| `deque<Elem> c` | 默认构造函数；创建一个不包含任何元素的空双端队列 |
| `deque<Elem> c(c2)` | 拷贝构造函数；创建一个作为c2副本的新双端队列（所有元素都被拷贝） |
| `deque<Elem> c = c2` | 拷贝构造函数；创建一个作为c2副本的新双端队列（所有元素都被拷贝） |
| `deque<Elem> c(rv)` | 移动构造函数；创建一个新双端队列，获取右值rv的内容（自C++11起） |
| `deque<Elem> c = rv` | 移动构造函数；创建一个新双端队列，获取右值rv的内容（自C++11起） |
| `deque<Elem> c(n)` | 创建一个由默认构造函数创建的n个元素的双端队列 |
| `deque<Elem> c(n, elem)` | 创建一个用n个元素elem的副本初始化的双端队列 |
| `deque<Elem> c(beg, end)` | 创建一个用范围[beg,end)的元素初始化的双端队列 |
| `deque<Elem> c(initlist)` | 创建一个用初始化列表initlist的元素初始化的双端队列（自C++11起） |
| `deque<Elem> c = initlist` | 创建一个用初始化列表initlist的元素初始化的双端队列（自C++11起） |
| `c.~deque()` | 销毁所有元素并释放内存 |

Deque operations differ from vector operations in only two ways:

- Deques do not provide the functions for capacity (`capacity()` and `reserve()`).
- Deques do provide direct functions to insert and to delete the first element (`push_front()` and `pop_front()`).

Because the other operations are the same, they are not explained again here. See Section 7.3.2, page 273, for a description of them.

Note, however, that `shrink_to_fit()` was added with C++11 as nonbinding request to shrink the internal memory to fit the number of elements. You might argue that `shrink_to_fit()` makes no sense for deques because they are allowed to free blocks of memory. However, the memory that contains all the pointers to the blocks of memory usually does not shrink, which might change with this call.

8 `shrink_to_fit()` manipulates the deque because it invalidates references, pointers, and iterators to elements. However, it is listed as a nonmodifying operation because it does not manipulate the logical contents of the container.

### Table 7.17. Nonmodifying Operations of Deques

| Operation | Effect |
|---|---|
| `c.empty()` | 返回容器是否为空（等效于`size()==0`，但可能更快） |
| `c.size()` | 返回当前元素数量 |
| `c.max_size()` | 返回可能的最大元素数量 |
| `c.shrink_to_fit()` | 请求将容量减少以适应元素数量（自C++11起）⁸ |
| `c1 == c2` | 返回`c1`是否等于`c2`（对元素调用`==`） |
| `c1 != c2` | 返回`c1`是否不等于`c2`（等效于`!(c1==c2)`） |
| `c1 < c2` | 返回`c1`是否小于`c2` |
| `c1 > c2` | 返回`c1`是否大于`c2`（等效于`c2<c1`） |
| `c1 <= c2` | 返回`c1`是否小于或等于`c2`（等效于`!(c2<c1)`） |
| `c1 >= c2` | 返回`c1`是否大于或等于`c2`（等效于`!(c1<c2)`） |
| `c[idx]` | 返回索引`idx`的元素（无范围检查） |
| `c.at(idx)` | 返回索引`idx`的元素（如果`idx`超出范围则抛出范围错误异常） |
| `c.front()` | 返回第一个元素（不检查是否存在第一个元素） |
| `c.back()` | 返回最后一个元素（不检查是否存在最后一个元素） |
| `c.begin()` | 返回指向第一个元素的随机访问迭代器 |
| `c.end()` | 返回指向最后一个元素之后位置的随机访问迭代器 |
| `c.cbegin()` | 返回指向第一个元素的常量随机访问迭代器（自C++11起） |
| `c.cend()` | 返回指向最后一个元素之后位置的常量随机访问迭代器（自C++11起） |
| `c.rbegin()` | 返回反向迭代的第一个元素的反向迭代器 |
| `c.rend()` | 返回反向迭代的最后一个元素之后位置的反向迭代器 |
| `c.crbegin()` | 返回反向迭代的第一个元素的常量反向迭代器（自C++11起） |
| `c.crend()` | 返回反向迭代的最后一个元素之后位置的常量反向迭代器（自C++11起） |

In addition, note that you still must consider the following:

- No member functions for element access (except `at()`) check whether an index or an iterator is valid.
- An insertion or deletion of elements might cause a reallocation. Thus, any insertion or deletion invalidates all pointers, references, and iterators that refer to other elements of the deque. The exception is when elements are inserted at the front or the back. In this case, references and pointers to elements stay valid, but iterators don't.

| Operation | Effect |
| :--- | :--- |
| `c = c2` | 将c2的所有元素赋值给c |
| `c = rv` | 将右值rv的所有元素移动赋值给c（自C++11起） |
| `c = initlist` | 将初始化列表initlist的所有元素赋值给c（自C++11起） |
| `c.assign(n, elem)` | 赋值n个元素elem的副本 |
| `c.assign(beg, end)` | 赋值范围[beg,end)的元素 |
| `c.assign(initlist)` | 赋值初始化列表initlist的所有元素 |
| `c1.swap(c2)` | 交换c1和c2的数据 |
| `swap(c1, c2)` | 交换c1和c2的数据 |
| `c.push_back(elem)` | 在末尾追加elem的副本 |
| `c.pop_back()` | 删除最后一个元素（不返回它） |
| `c.push_front(elem)` | 在开头插入elem的副本 |
| `c.pop_front()` | 删除第一个元素（不返回它） |
| `c.insert(pos, elem)` | 在迭代器位置pos之前插入elem的副本，并返回新元素的位置 |
| `c.insert(pos, n, elem)` | 在迭代器位置pos之前插入n个elem的副本，并返回第一个新元素的位置（如果没有新元素则返回pos） |
| `c.insert(pos, beg, end)` | 在迭代器位置pos之前插入范围[beg,end)的所有元素的副本，并返回第一个新元素的位置（如果没有新元素则返回pos） |
| `c.insert(pos, initlist)` | 在迭代器位置pos之前插入初始化列表initlist的所有元素的副本，并返回第一个新元素的位置（如果没有新元素则返回pos；自C++11起） |
| `c.emplace(pos, args...)` | 在迭代器位置pos之前插入用args初始化的元素的副本，并返回新元素的位置（自C++11起） |
| `c.emplace_back(args...)` | 在末尾追加用args初始化的元素的副本（不返回任何内容；自C++11起） |
| `c.emplace_front(args...)` | 在开头插入用args初始化的元素的副本（不返回任何内容；自C++11起） |
| `c.erase(pos)` | 删除迭代器位置pos处的元素，并返回下一个元素的位置 |
| `c.erase(beg, end)` | 删除范围[beg,end)的所有元素，并返回下一个元素的位置 |
| `c.resize(num)` | 将元素数量更改为num（如果size()增长，新元素由其默认构造函数创建） |
| `c.resize(num, elem)` | 将元素数量更改为num（如果size()增长，新元素是elem的副本） |
| `c.clear()` | 删除所有元素（清空容器） |

