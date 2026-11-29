
函数名（`__func__`）也可能包含在消息中。假设 `assert()` 在其未被求值时会被求值，可能是一个严重错误。例如，在通常的编译器设置下，`assert(p!=nullptr)` 会在调试期间捕获错误，但在最终发布的产品中不会。

有关管理断言的方法，参见 §13.4。

## 30.4.3 system_error

在 `<system_error>` 中，标准库提供了一个用于报告来自操作系统和更低层系统组件的错误的框架。例如，我们可以编写一个函数来检查文件名，然后像这样打开文件：

```cpp
ostream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path);    // split into {path,name}

    error_code err {does_directory_exist(dn.first)};  // ask "the system" about the path
    if (err) {  // err!=0 means error

        // ... see if anything can be done ...

        if (cannot_handle_err)
            throw system_error(err);
    }

    // ...
    return ofstream(path);
}
```

假设“系统”不知道 C++ 异常，我们别无选择，只能处理错误码；唯一的问题是“在哪里？”和“如何处理？”在 `<system_error>` 中，标准库提供了对错误码进行分类、将特定于系统的错误码映射为更可移植的错误码，以及将错误码映射为异常的工具：

| 系统错误类型 | |
| --- | --- |
| `error_code` | 保存一个标识错误的值以及该错误的类别；特定于系统（§30.4.3.1） |
| `error_category` | 用于标识特定种类（类别）错误码的来源和编码的类型的基类（§30.4.3.2） |
| `system_error` | 一个包含 `error_code` 的 `runtime_error` 异常（§30.4.3.3） |
| `error_condition` | 保存一个标识错误的值以及该错误的类别；可能可移植（§30.4.3.4） |
| `errc` | 一个 `enum class`，包含来自 `<cerrno>` 的错误码枚举器（§40.3）；基本上是 POSIX 错误码 |
| `future_errc` | 一个 `enum class`，包含来自 `<future>` 的错误码枚举器（§42.4.4） |
| `io_errc` | 一个 `enum class`，包含来自 `<ios>` 的错误码枚举器（§38.4.4） |

### 30.4.3.1 错误码

当错误以错误码的形式从较低层“冒泡”上来时，我们必须处理它所代表的错误，或者将其转换为异常。但首先我们必须对它进行分类：不同的系统对相同的问题使用不同的错误码，而且不同的系统就是有不同的错误种类。

| error_code (§iso.19.5.2) |
| --- |
| `error_code ec {};` 默认构造函数：ec{0,&generic_category}；noexcept |
| `error_code ec(n,cat);` ec={n,cat}；cat 是一个 error_category，n 是一个 int，表示 cat 中的错误；noexcept |
| `error_code ec (n);` ec={n,&generic_category}；n 表示一个错误；n 是类型 EE 的值，且 is_error_code_enum<EE>::value==true；noexcept |
| `ec.assign(n,cat)` ec={n,cat}；cat 是一个 error_category；n 表示一个错误；n 是类型 EE 的值，且 is_error_code_enum<EE>::value==true；noexcept |
| `ec=n` ec={n,&generic_category}；ec=make_error_code(n)；n 表示一个错误；n 是类型 EE 的值，且 is_error_code_enum<EE>::value==true；noexcept |
| `ec.clear()` ec={0,&generic_category()}；noexcept |
| `n=ec.value()` n 是 ec 存储的值；noexcept |
| `cat=ec.category()` cat 是对 ec 存储的类别的引用；noexcept |
| `s=ec.message()` s 是一个表示 ec 的字符串，可能用作错误消息；ec.category().message(ec.value()) |
| `bool b (ec);` 将 ec 转换为 bool；如果 ec 表示一个错误，则 b 为 true；也就是说，b==false 表示“无错误”；explicit |
| `ec==ec2` ec 和 ec2 中任一或两者都可以是 error_code；要比较相等，ec 和 ec2 必须具有等价的 category 和等价的值；如果 ec 和 ec2 是同一类型，等价性由 == 定义；如果不是，等价性由 category().equivalent() 定义。 |
| `ec!=ec2` `!(ec==ec2)` |
| `ec<ec2` 一个顺序：`((ec.category()==ec2.category()) && ec.value()<ec2.value())` |
| `e==ec.default_error_condition()` e 是对 error_condition 的引用：ec.category().default_error_condition(ec.value()) |
| `os<<ec` 将 `ec.message()` 写入 ostream `os` |
| `ec=make_error_code(e)` e 是一个错误：ec=error_code(static_cast<int>(e),&generic_category()) |

对于表示错误码这一简单概念的类型，`error_code` 提供了许多成员。它基本上是一个从整数到指向 `error_category` 的指针的简单映射：

```cpp
class error_code {
public:
    // representation: {value,category} of type {int,const error_category*}
};
```

`error_category` 是一个接口，指向从 `error_category` 派生的类的对象。因此，`error_category` 通过引用传递，并以指针形式存储。每个独立的 `error_category` 由一个唯一对象表示。

再次考虑 `open_file()` 示例：

```cpp
ostream& open_file(const string& path)
{
    auto dn = split_into_directory_and_name(path);    // split into {path,name}

    if (error_code err {does_directory_exist(dn.first)}) {    // ask "the system" about the path
        if (err==errc::permission_denied) {
            // ...
        }
        else if (err==errc::not_a_directory) {
            // ...
        }
        throw system_error(err); // can't do anything locally
    }

    // ...
    return ofstream(path);
}
```

`errc` 错误码在 §30.4.3.6 中描述。注意，我使用了 if-then-else 链，而不是更明显的 switch 语句。原因是 `==` 是根据等价性定义的，同时考虑了错误 `category()` 和错误 `value()`。

对 `error_code` 的操作是特定于系统的。在某些情况下，可以使用 §30.4.3.5 中描述的机制将错误码映射为错误条件（§30.4.3.4）。使用 `default_error_condition()` 从 `error_code` 中提取 `error_condition`。`error_condition` 通常包含的信息比 `error_code` 少，因此通常最好保留 `error_code`，仅在需要时提取其 `error_condition`。

操作 `error_code` 不会改变 `errno` 的值（§13.1.2，§40.3）。标准库不会改变其他库提供的错误状态。

### 30.4.3.2 错误类别

`error_category` 表示错误的分类。具体错误由从 `error_category` 类派生的类表示：

```cpp
class error_category {
public:
    // ... interface to specific categories derived from error_category ...
};
```

| | |
| --- | --- |
| | **error_category (§19.5.1.1)** |
| **cat.error_category()** | 析构函数；virtual；noexcept |
| **s=cat.name()** | **s** 是 **cat** 的名称；**s** 是 C 风格字符串；virtual；noexcept |
| **ec=cat.default_error_condition(n)** **cat.equivalent(n,ec)** | **ec** 是 **cat** 中 **n** 的 **error_condition**；virtual；noexcept **ec.category()==cat** 和 **ec.value()==n** 是否成立？ |
| **cat.equivalent(ec,n)** | **ec** 是一个 **error_condition**；virtual；noexcept **ec.category()==cat** 和 **ec.value()==n** 是否成立？ |
| **s=cat.message(n)** **cat==cat2** **cat1==cat2** **cat1<cat2** | **ec** 是一个 **error_code**；virtual；noexcept **s** 是一个 **string**，描述 **cat** 中的错误 **n**；virtual **cat** 是否与 **cat2** 是同一类别？noexcept !(**cat**==**cat2**)；noexcept 在基于 **error_category** 地址的顺序中，**cat<cat2** 是否成立：**std::less<const error_category*>(cat, cat2)**？noexcept |

由于 *error_category* 被设计为用作基类，因此不提供复制或移动操作。通过指针或引用访问 *error_category*。

有四个命名的标准库类别：

| | |
| --- | --- |
| | **标准库错误类别（§19.5.1.1）** |
| **ec=generic_category()** **ec=system_category()** | **ec.name()=="generic"**；**ec** 是对 *error_category* 的引用 **ec.name()=="system"**；**ec** 是对 *error_category* 的引用；表示系统错误；如果 **ec** 对应于 POSIX 错误，则 **ec.value()** 等于该错误的 *errno* |
| **ec=future_category()** | **ec.name()=="future"**；**ec** 是对 *error_category* 的引用；表示来自 *<future>* 的错误 |
| **iostream_category()** | **ec.name()=="iostream"**；**ec** 是对 *error_category* 的引用；表示来自 *iostream* 库的错误 |

这些类别是必要的，因为一个简单的整数错误码在不同上下文（*类别*）中可能具有不同的含义。例如，在 POSIX 中，**1** 表示“不允许操作”（*EPERM*），作为 *iostream* 错误，**1** 是所有错误的通用代码（*state*），作为 *future* 错误，**1** 表示“future 已被检索”（*future_already_retrieved*）。

### 30.4.3.3 异常 system_error

*system_error* 用于报告最终源自标准库中处理操作系统的部分的错误。它传递一个 *error_code*，并可选地传递一个错误消息字符串：

```cpp
class system_error : public runtime_error {
public:
  // ... 
};
```
