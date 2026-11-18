

bool operator<(const directory_entry& rhs) const noexcept;
33 返回：pathobject < rhs.pathobject。
bool operator<=(const directory_entry& rhs) const noexcept;
34 返回：pathobject <= rhs.pathobject。
bool operator>(const directory_entry& rhs) const noexcept;
35 返回：pathobject > rhs.pathobject。
bool operator>=(const directory_entry& rhs) const noexcept;
36 返回：pathobject >= rhs.pathobject。

## 30.10.13 类 directory_iterator

类型为 directory_iterator 的对象为目录中每个文件的路径及任何缓存属性值（30.10.12）提供一个 directory_entry 元素序列的迭代器，或者针对实现定义的类目录文件。[ 注：要迭代子目录，请参见类 recursive_directory_iterator（30.10.14）。— 结束注 ]

```
namespace std::filesystem {
class directory_iterator {
public:
  using iterator_category = input_iterator_tag;
  using value_type        = directory_entry;
  using difference_type   = ptrdiff_t;
  using pointer           = const directory_entry*;
  using reference         = const directory_entry&;

// 30.10.13.1, member functions:
  directory_iterator() noexcept;
  explicit directory_iterator(const path& p);
  directory_iterator(const path& p, directory_options options);
  directory_iterator(const path& p, error_code& ec) noexcept;
  directory_iterator(const path& p, directory_options options,
                     error_code& ec) noexcept;
  error_code ec() noexcept;
  directory_iterator(const directory_iterator& rhs);
  directory_iterator(directory_iterator&& rhs) noexcept;
  ~directory_iterator();
  directory_iterator& operator=(const directory_iterator& rhs);
  directory_iterator& operator=(directory_iterator&& rhs) noexcept;

  const directory_entry& operator*() const;
  const directory_entry* operator->() const;
  directory_iterator&    increment(error_code& ec) noexcept;

  // other members as required by 27.2.3, input iterators
};
}
```

directory_iterator 满足输入迭代器的要求（27.2.3）。

如果类型为 directory_iterator 的迭代器报告错误或已越过最后一个目录元素，则该迭代器应等于结束迭代器值。directory_iterator 的默认构造函数应创建等于结束迭代器值的迭代器，并且这应是结束迭代器的唯一有效迭代器。

条件。

- 4 结束迭代器不可解引用。
- 5 两个迭代器始终相等。结束迭代器不应等于非结束迭代器。
- 6 对通过解引用 directory_iterator 获得的 directory_entry 对象调用 path() 成员的结果是对 path 对象的引用，该 path 对象由构造迭代器时的目录参数组成，并仿佛通过 operator/= 追加了目录条目的文件名。
- 7 目录迭代不应为当前（点）和父目录（点-点）目录产生目录条目。
- 8 通过对 directory_iterator 进行连续递增并解引用所获得的目录条目的顺序未指定。
- 9 构造函数和非 const 的 directory_iterator 成员函数将任何缓存属性（30.10.12）的值存储在 operator*() 返回的 directory_entry 元素中。directory_iterator 成员函数不得直接或间接调用任何 directory_entry 刷新函数。[注：存储缓存属性值的确切机制未向用户公开。为便于说明，类 directory_iterator 在 30.10.12 中显示为类 directory_entry 的友元。—— 结束注]
- 10 [注：执行目录迭代的程序可能希望测试通过解引用 directory_iterator 获得的路径是否实际存在。它可能是指向不存在文件的符号链接。为删除和重命名条目等目的递归遍历目录树的程序可能希望避免跟随符号链接。—— 结束注]
- 11 [注：在为目录构造 directory_iterator 之后，如果从目录中删除了或添加了文件，随后递增迭代器是否会导致引用已删除或已添加目录条目的迭代器是未指定的。参见 POSIX readdir_r。—— 结束注]

### 30.10.13.1 directory_iterator 成员 [fs.dir.itr.members]

```
directory_iterator() noexcept;
```

- 1 效果：构造结束迭代器。

```
explicit directory_iterator(const path& p);
directory_iterator(const path& p, directory_options options);
directory_iterator(const path& p, error_code& ec) noexcept;
directory_iterator(const path& p, directory_options options, error_code& ec) noexcept;
```

- 2 效果：对于 p 解析到的目录，构造一个迭代器，用于表示目录中文件的 directory_entry 元素序列的第一个元素（如果有）；否则为结束迭代器。但是，如果 (options & directory_options::skip_permission_denied) != directory_options::none 且构造过程中遇到指示拒绝访问 p 权限的错误，则构造结束迭代器且不报告错误。

- 3 抛出：如 30.10.7 中所规定。

- 4 [注：要遍历当前目录，请使用 directory_iterator(".") 而非 directory_iterator("")。—— 结束注]

```
directory_iterator(const directory_iterator& rhs);
directory_iterator(directory_iterator&& rhs) noexcept;
```

- 5 效果：构造 directory_iterator 类的对象。

- 6 后置条件：*this 具有 rhs 的原始值。

```
directory_iterator& operator=(const directory_iterator& rhs);
```

- 7 效果：如果 *this 和 rhs 是同一对象，则该成员无效。
- 8 后置条件：*this 具有 rhs 的原始值。
- 9 返回：*this。

```
directory_iterator& operator++();
directory_iterator& increment(error_code& ec) noexcept;
```

- 10 效果：如输入迭代器（27.2.3）的前置递增操作中所规定。
- 11 返回：*this。
- 12 抛出：如 30.10.7 中所规定。

### 30.10.13.2 directory_iterator 非成员函数 [fs.dir.itr.nonmembers]

1 这些函数为 directory_iterator 启用范围访问。

```
directory_iterator begin(directory_iterator iter) noexcept;
```

- 2 返回：iter。

```
directory_iterator end(const directory_iterator&) noexcept;
```

- 3 返回：directory_iterator()。

## 30.10.14 类 recursive_directory_iterator [fs.class.rec.dir.itr]

1 类型为 recursive_directory_iterator 的对象为目录或实现定义的类目录文件类型及其子目录中的文件提供一个 directory_entry 元素序列的迭代器。

```
namespace std::filesystem {
class recursive_directory_iterator {
public:
using iterator_category = input_iterator_tag;
using value_type = directory_entry;
using difference_type = ptrdiff_t;
using pointer = const directory_entry*;
using reference = const directory_entry&;
// 30.10.14.1, constructors and destructor
recursive_directory_iterator() noexcept;
explicit recursive_directory_iterator(const path& p);
recursive_directory_iterator(const path& p, directory_options options);
recursive_directory_iterator(const path& p, directory_options options,
error_code& ec) noexcept;
recursive_directory_iterator(const path& p, error_code& ec) noexcept;
recursive_directory_iterator(const recursive_directory_iterator& rhs);
recursive_directory_iterator(recursive_directory_iterator&& rhs) noexcept;
~recursive_directory_iterator();
// 30.10.14.1, observers
directory_options options() const;
int depth() const;
bool recursion_pending() const;
const directory_entry& operator*() const;
const directory_entry* operator->() const;
// 30.10.14.1 modifiers
recursive_directory_iterator&
operator=(const recursive_directory_iterator& rhs);
recursive_directory_iterator&
operator=(recursive_directory_iterator&& rhs) noexcept;

recursive_directory_iterator& operator++();
recursive_directory_iterator& increment(error_code& ec) noexcept;

void pop();
void pop(error_code& ec);
void disable_recursion_pending();

// other members as required by 27.2.3, input iterators
};
}
```

对不可解引用的迭代器调用 options、depth、recursion_pending、pop 或 disable_recursion_pending 会导致未定义行为。

除非另有说明，recursive_directory_iterator 的行为与 directory_iterator 相同。

[注：如果正在迭代的目录结构包含循环，则结束迭代器可能不可达。—— 结束注]

### 30.10.14.1 recursive_directory_iterator 成员 [fs.rec.dir.itr.members]

```
recursive_directory_iterator() noexcept;
```

效果：构造结束迭代器。

```
explicit recursive_directory_iterator(const path& p);
recursive_directory_iterator(const path& p, directory_options options);
recursive_directory_iterator(const path& p, directory_options options, error_code& ec) noexcept;
recursive_directory_iterator(const path& p, error_code& ec) noexcept;
```

效果：构造一个表示 p 解析到的目录中第一个条目的迭代器（如果有）；否则为结束迭代器。但是，如果 (options & directory_options::skip_permission_denied) != directory_options::none 且构造过程中遇到指示拒绝访问 p 权限的错误，则构造结束迭代器且不报告错误。

后置条件：对于带有 directory_options 参数的签名，options() == options；否则 options() == directory_options::none。

抛出：如 30.10.7 中所规定。

[注：要遍历当前目录，请使用 recursive_directory_iterator(".") 而非 recursive_directory_iterator("")。—— 结束注]

[注：默认情况下，recursive_directory_iterator 不跟随目录符号链接。要跟随目录符号链接，请将 options 指定为 directory_options::follow_directory_symlink —— 结束注]

```
recursive_directory_iterator(const recursive_directory_iterator& rhs);
```

效果：构造 recursive_directory_iterator 类的对象。

后置条件：

