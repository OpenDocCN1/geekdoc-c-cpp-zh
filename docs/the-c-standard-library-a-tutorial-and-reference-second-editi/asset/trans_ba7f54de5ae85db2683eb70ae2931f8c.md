

- 调用已移除元素的析构函数。
- T 是排序值的类型：
  - 对于（无序）集合和多重集，它是元素的类型。
  - 对于（无序）映射和多重映射，它是键的类型。
- 该函数不会使指向其他元素的迭代器和引用失效。
- 如果比较测试或哈希函数对象抛出异常，该函数可能会抛出异常。
- 由 set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap 提供。
- 对于（前向）列表，remove() 提供相同的功能（参见第 8.8.1 节，第 420 页）。对于其他容器，可以使用 remove() 算法（参见第 11.7.1 节，第 575 页）。

```
iterator container::erase (const_iterator pos)
```

- 删除迭代器 pos 位置处的元素。
- 返回后一个元素的位置（或 end()）。
- 调用已移除元素的析构函数。
- 调用者必须确保迭代器 pos 是有效的。例如：
  call.erase(call.end()); // ERROR => undefined behavior
- 对于 vector 和 deque，此操作可能会使指向其他元素的迭代器和引用失效。
- 对于所有其他容器，指向其他元素的迭代器和引用保持有效。
- 对于 vector、deque 和 list，该函数不会抛出异常。对于关联容器和无序容器，如果比较测试或哈希函数对象抛出异常，该函数可能会抛出异常。
- 在 C++11 之前，对于关联容器，返回类型为 void，并且使用类型 iterator 而不是 const_iterator。
- 对于使用迭代器作为元素的集合，自 C++11 以来，调用 erase() 可能会产生歧义。出于此原因，C++11 已修复以同时为 erase(iterator) 和 erase(const_iterator) 提供重载。
- 由 vector、deque、list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

```
iterator container::erase (const_iterator beg, const_iterator end)
```

- 删除范围 [beg,end) 中的元素。
- 返回进入时最后一个被删除元素之后的元素的位置（或 end()）。
- 与范围一致，所有元素（包括 beg 但不包括 end）都会被删除。
- 调用已移除元素的析构函数。
- 调用者必须确保 beg 和 end 定义了容器的一部分的有效范围。
- 对于 vector 和 deque，此操作可能会使指向其他元素的迭代器和引用失效。
- 对于所有其他容器，指向其他元素的迭代器和引用保持有效。
- 对于 vector、deque 和 list，该函数不会抛出异常。对于关联容器和无序容器，如果比较测试或哈希函数对象抛出异常，该函数可能会抛出异常。
- 在 C++11 之前，对于关联容器，返回类型为 void，并且使用类型 iterator 而不是 const_iterator。
- 由 vector、deque、list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

```
void container::pop_front ()
```

- 删除容器的第一个元素。
- 等效于
  container.erase(container.begin())
  或者对于前向列表，等效于
  container.erase_after(container.before_begin())
- 如果容器为空，行为未定义。因此，调用者必须确保容器至少包含一个元素（empty()）。
- 该函数不会抛出异常。
- 指向其他元素的迭代器和引用保持有效。
- 由 deque、list、forward list 提供。

```
void container::pop_back ()
```

- 删除容器的最后一个元素。
- 等效于
  container.erase(prev(container.end()))
- 如果容器为空，行为未定义。因此，调用者必须确保容器至少包含一个元素（empty()）。
- 该函数不会抛出异常。
- 指向其他元素的迭代器和引用保持有效。
- 对于 string，自 C++11 起提供。
- 由 vector、deque、list、string 提供。

```
void container::clear ()
```

- 删除所有元素（清空容器）。
- 调用已移除元素的析构函数。
- 使指向容器的所有迭代器和引用失效。
- 对于 vector、deque 和 string，它甚至会使由 end() 或 cend() 返回的任何尾后迭代器失效。
- 该函数不会抛出异常（在 C++11 之前，对于 vector 和 deque，如果复制构造函数或赋值运算符抛出异常，该函数可能会抛出异常）。
- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

## 8.7.4 调整大小

```
void container::resize(size_type num)
void container::resize(size_type num, const T& value)
```

- 将元素数量更改为 num。
- 如果进入时 size() 为 num，则它们没有效果。
- 如果进入时 num 大于 size()，则会创建额外元素并将其追加到容器末尾。第一种形式通过调用默认构造函数创建新元素；第二种形式将新元素创建为 value 的副本。
- 如果进入时 num 小于 size()，则会在末尾删除元素以获得新大小。在此情况下，它们会调用已移除元素的析构函数。
- 对于 vector 和 deque，此操作可能会使指向其他元素的迭代器和引用失效。对于所有其他容器，指向其他元素的迭代器和引用保持有效。
- 对于 vector 和 deque，只要元素的构造函数或赋值运算符不抛出异常，这些函数要么成功要么没有效果。对于 list 和 forward list，这些函数要么成功要么没有效果。
- 在 C++11 之前，value 是按值传递的。
- 对于 string，value 是按值传递的。
- 由 vector、deque、list、forward list、string 提供。

## 8.8 列表和前向列表的特殊成员函数

### 8.8.1 列表（和前向列表）的特殊成员函数

```
void list::remove(const T& value)
void list::remove_if(UnaryPredicate op)
```

- remove() 删除所有值为 value 的元素。
- remove_if() 删除所有一元谓词 op(elem) 为 true 的元素。
- 注意，op 在函数调用期间不应更改其状态。详情请参见第 10.1.4 节，第 483 页。
- 两者都会调用已移除元素的析构函数。
- 剩余元素的顺序保持稳定。
- 这是 remove() 算法的特殊版本，在第 11.7.1 节，第 575 页中讨论。
- T 是容器元素的类型。
- 有关更多详细信息和示例，请参见第 7.5.2 节，第 294 页。
- 只有在元素比较可能抛出异常时，这些函数才可能抛出异常。
- 由 list、forward list 提供。

```
void list::unique ()
```

```
void list::unique (BinaryPredicate op)
```

- 删除（前向）列表元素的后续重复项，使每个元素的值都不同于其后一个元素的值。
- 第一种形式删除所有前一个值相等的元素。
- 第二种形式删除所有紧跟在元素 e 之后且二元谓词 op(elem,e) 为 true 的元素。换句话说，谓词不用于将元素与其前驱进行比较；而是将元素与之前未被移除的元素进行比较。
- 注意，op 在函数调用期间不应更改其状态。详情请参见第 10.1.4 节，第 483 页。
- 两者都会调用已移除元素的析构函数。
- 这些是 unique() 算法的特殊版本（参见第 11.7.2 节，第 578 页）。
- 如果元素比较不抛出异常，这些函数不会抛出异常。
- 由 list、forward list 提供。

```
void list::splice (const_iterator pos, list& source)
```

```
void list::splice (const_iterator pos, list&& source)
```

- 将列表 source 的所有元素移动到 *this 中，并将其插入到迭代器 pos 的位置。
- 调用后，source 为空。
- 如果 source 和 *this 相同，行为未定义。因此，调用者必须确保 source 是一个不同的列表。要在同一个列表内移动元素，必须使用 splice() 的以下形式。
- 调用者必须确保 pos 是 *this 的有效位置；否则，行为未定义。
- 指向 source 成员的指针、迭代器和引用保持有效。因此，之后它们属于 this。
- 此函数不会抛出异常。
- 第二种形式自 C++11 起可用。在 C++11 之前，使用类型 iterator 而不是 const_iterator。
- 由 list 提供。

```
void list::splice (const_iterator pos, list& source, const_iterator sourcePos)
```

```
void list::splice (const_iterator pos, list&& source, const_iterator sourcePos)
```

- 将列表 source 中位置 sourcePos 处的元素移动到 *this 中，并将其插入到迭代器 pos 的位置。
- source 和 *this 可以相同。在此情况下，元素在列表内部移动。

