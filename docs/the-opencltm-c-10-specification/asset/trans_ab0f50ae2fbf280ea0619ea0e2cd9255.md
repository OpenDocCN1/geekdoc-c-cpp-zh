
```
pipe& operator=(const pipe&) = delete;
pipe& operator=(pipe&&) = delete;
pipe* operator&() = delete;

bool write(const T& ref) noexcept;
reservation<memory_scope_work_item> reserve(uint num_packets) noexcept;
reservation<memory_scope_work_group> work_group_reserve(
    uint num_packets) noexcept;
reservation<memory_scope_sub_group> sub_group_reserve(
    uint num_packets) noexcept;

uint num_packets() const noexcept;
uint max_packets() const noexcept;
};
}
```

## 3.12.4. pipe 类方法

### pipe::read

```
bool read(T& ref) const noexcept;
```

将数据包从管道读取到 ref 中。

如果读取成功则返回 true，如果管道为空则返回 false。

### pipe::write

```
bool write(const T& ref) noexcept;
```

将由 ref 指定的数据包写入管道。如果写入成功则返回 true，如果管道已满则返回 false。

### pipe::reserve

```
reservation reserve(uint num_packets) const noexcept;
reservation reserve(uint num_packets) noexcept;
```

为从/向管道读取/写入保留 num_packets 个条目。如果保留成功，则返回一个有效的 reservation。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

### pipe::work_group_reserve

```
reservation work_group_reserve(uint num_packets) const noexcept;
reservation work_group_reserve(uint num_packets) noexcept;
```

为从/向管道读取/写入保留 num_packets 个条目。如果保留成功，则返回一个有效的 reservation。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

### pipe::sub_group_reserve

```
reservation sub_group_reserve(uint num_packets) const noexcept;
reservation sub_group_reserve(uint num_packets) noexcept;
```

为从/向管道读取/写入保留 num_packets 个条目。如果保留成功，则返回一个有效的 reservation。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

### pipe::num_packets

```
uint num_packets() const noexcept;
```

返回当前已写入管道但尚未从管道读取的数据包数量。管道中可用条目的数量是一个动态值。返回的值应立即被视为过期。

### pipe::max_packets

```
uint max_packets() const noexcept;
```

返回创建管道时指定的最大数据包数量。

### pipe::reservation::read

```
bool pipe::reservation::read(uint index, T& ref) const noexcept;
```

将管道保留区域中由 index 指代的数据包读取到 ref 中。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

如果读取成功则返回 true，否则返回 false。

### pipe::reservation::write

```
bool pipe::reservation::write(uint index, const T& ref) noexcept;
```

将由 ref 指定的数据包写入管道保留区域中由 index 指代的位置。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

如果写入成功则返回 true，否则返回 false。

### pipe::reservation::commit

```
void pipe::reservation::commit() const noexcept;
void pipe::reservation::commit() noexcept;
```

表示与 reservation 相关的 num_packets 的所有读取/写入操作已完成。

### pipe::reservation::is_valid

```
bool pipe::reservation::is_valid();
```

如果 reservation 是有效的保留，则返回 true，否则返回 false。

### pipe::reservation::operator bool

```
explicit pipe::reservation::operator bool() const noexcept;
```

如果 reservation 是有效的保留，则返回 true，否则返回 false。

## 3.12.5. pipe_storage 类

pipe_storage 对象的生命周期与其声明所在的程序相同。该类型的变量不在设备之间共享。

pipe_storage 模板类中的 N 指定对象可以容纳的最大数据包数量。

```
namespace cl
{
template<class T, size_t N>
struct pipe_storage: marker_type
{
	pipe_storage();
	pipe_storage(const pipe_storage&) = default;
	pipe_storage(pipe_storage&&) = default;

	pipe_storage& operator=(const pipe_storage&) = delete;
	pipe_storage& operator=(pipe_storage&&) = delete;
	pipe_storage* operator&() = delete;

	template<pipe_access Access = pipe_access::read>
	pipe<T, Access> get() const noexcept
};

template<pipe_access Access = pipe_access::read, class T, size_t N>
pipe<T, Access> make_pipe(const pipe_storage<T, N>& ps);
}
```

## 3.12.6. pipe_storage 类方法及 make_pipe 函数

### pipe_storage::get

```
template<pipe_access Access = pipe_access::read>
pipe<T, Access> get() noexcept;
```

从 pipe_storage 对象构造一个只读或只写管道。一个内核只能将一个管道访问器与一个 pipe_storage 对象相关联。

### make_pipe

```
template<pipe_access Access = pipe_access::read, class T, size_t N>
pipe<T, Access> make_pipe(const pipe_storage<T, N>& ps);
```

从 pipe_storage 对象构造一个只读或只写管道。一个内核只能将一个管道访问器与一个 pipe_storage 对象相关联。

## 3.12.7. 使用保留进行操作排序

`reservation::read` 和 `reservation::write` 管道函数可用于读取或写入数据包索引。这些函数可以一次或多次读取或写入数据包索引。如果某个保留用于写入的数据包索引未使用 `reservation::write` 方法写入，则该管道中该数据包的内容是未定义的。`reservation::commit` 会移除管道中保留用于读取的条目。`reservation::commit` 确保保留用于写入的条目作为一个连续的包集合按顺序全部添加到管道中。

在设备上执行的内核中，每个工作项（work-item）或工作组（work-group）对于管道只能有 `CL_DEVICE_PIPE_MAX_ACTIVE_RESERVATIONS`（参见 *Table 4.3*）个有效保留（即已保留但未提交的保留）。

由工作项创建的工作项级保留在管道中的顺序与其在程序中的顺序一致。属于同一工作组的不同工作项创建的保留可以使用工作组屏障函数进行排序。属于不同工作组的工作项级保留的顺序由实现定义。

由工作组创建的工作组级保留在管道中的顺序与其在程序中的顺序一致。不同工作组创建的工作组级保留的顺序由实现定义。

## 3.12.8. 要求

### 数据

`pipe` 和 `pipe_storage` 类模板中的模板参数 `T` 表示存储在管道中的数据类型的。类型 `T` 必须是一个 POD 类型，即满足 `is_pod<T>::value == true`。

### 工作组操作

所有工作组特定函数必须由执行内核的所有工作组工作项以相同的参数值遇到，否则行为是未定义的。

### 子组操作

所有子组特定函数必须由执行内核的所有子组工作项以相同的参数值遇到，否则行为是未定义的。

## 3.12.9. 限制

### pipe

- `pipe` 类型不能用于类或 union 字段内部声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。
- 内核不能同时读取和写入同一个 `pipe` 对象。
- `pipe` 类型不能与 `global`、`local`、`private` 和 `constant` 地址空间存储类一起使用（参见 *显式地址空间存储类* 章节）。
- 对 `pipe` 类型应用 `sizeof` 运算符返回的值是实现定义的。

### reservation

- `reservation` 类型不能用于类或 union 字段内部声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。

