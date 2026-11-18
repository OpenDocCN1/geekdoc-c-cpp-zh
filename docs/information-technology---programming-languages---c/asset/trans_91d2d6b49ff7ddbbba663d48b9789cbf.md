

表 40 — 头文件 <ctime> 概要

| 类型 | 名称 |
| :--- | :--- |
| 宏: | CLOCKS_PER_SEC |
| 类型: | clock_t |
| 函数: | clock |

§ 18.10

## 19 诊断库 [diagnostics]

### 19.1 总则 [diagnostics.general]

1 本章描述了 C++ 程序可用于检测和报告错误条件的组件。

2 以下小节描述了用于报告多种异常条件、记录程序断言以及用于错误编号代码的全局变量的组件，如表 41 所总结。

表 41 — 诊断库摘要

| 小节 | 头文件 |
|---|---|
| 19.2 异常类 | <stdexcept> |
| 19.3 断言 | <cassert> |
| 19.4 错误编号 | <cerrno> |
| 19.5 系统错误支持 | <system_error> |

### 19.2 异常类 [std.exceptions]

1 标准 C++ 库提供用于报告 C++ 程序中某些错误（17.6.5.12）的类。在这些类所反映的错误模型中，错误分为两大类：逻辑错误和运行时错误。

2 逻辑错误的显著特征在于它们源于程序内部逻辑中的错误。理论上，它们是可预防的。

3 相比之下，运行时错误源于超出程序范围的事件。它们无法轻易预先预测。头文件 <stdexcept> 定义了几种预定义异常类型，用于报告 C++ 程序中的错误。这些异常通过继承相关联。

```
Header <stdexcept> synopsis
namespace std {
class logic_error;
class domain_error;
class invalid_argument;
class length_error;
class out_of_range;
class runtime_error;
class range_error;
class overflow_error;
class underflow_error;
}
```

### 19.2.1 类 logic_error [logic.error]

```
namespace std {
class logic_error : public exception {
public:
explicit logic_error(const string& what_arg);
explicit logic_error(const char* what_arg);
};
}
```

类 logic_error 定义了作为异常抛出的对象类型，用于报告据推测在程序执行前可检测到的错误，例如违反逻辑前置条件或类不变量的情况。

```
logic_error(const string& what_arg);
```

- 效果：构造一个类 logic_error 的对象。
- 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
logic_error(const char* what_arg);
```

- 效果：构造一个类 logic_error 的对象。
- 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.2 类 domain_error [domain.error]

```
namespace std {
class domain_error : public logic_error {
public:
explicit domain_error(const string& what_arg);
explicit domain_error(const char* what_arg);
};
}
```

类 domain_error 定义了由实现抛出的作为异常的对象类型，用于报告域错误。

```
domain_error(const string& what_arg);
```

- 效果：构造一个类 domain_error 的对象。
- 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
domain_error(const char* what_arg);
```

- 效果：构造一个类 domain_error 的对象。
- 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.3 类 invalid_argument [invalid.argument]

```
namespace std {
class invalid_argument : public logic_error {
public:
explicit invalid_argument(const string& what_arg);
explicit invalid_argument(const char* what_arg);
};
}
```

类 invalid_argument 定义了作为异常抛出的对象类型，用于报告无效参数。

```
invalid_argument(const string& what_arg);
```

- 效果：构造一个类 invalid_argument 的对象。
- 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
invalid_argument(const char* what_arg);
```

- 2 效果：构造一个类 invalid_argument 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
invalid_argument(const char* what_arg);
```

- 4 效果：构造一个类 invalid_argument 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.4 类 length_error [length.error]

```
namespace std {
class length_error : public logic_error {
public:
explicit length_error(const string& what_arg);
explicit length_error(const char* what_arg);
};
}
```

类 length_error 定义了作为异常抛出的对象类型，用于报告尝试生成长度超过其最大允许大小的对象。

```
length_error(const string& what_arg);
```

- 2 效果：构造一个类 length_error 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
length_error(const char* what_arg);
```

- 4 效果：构造一个类 length_error 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.5 类 out_of_range [out.of.range]

```
namespace std {
class out_of_range : public logic_error {
public:
explicit out_of_range(const string& what_arg);
explicit out_of_range(const char* what_arg);
};
}
```

类 out_of_range 定义了作为异常抛出的对象类型，用于报告不在预期范围内的参数值。

```
out_of_range(const string& what_arg);
```

- 2 效果：构造一个类 out_of_range 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
out_of_range(const char* what_arg);
```

- 4 效果：构造一个类 out_of_range 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.6 类 runtime_error [runtime.error]

```
namespace std {
class runtime_error : public exception {
public:
explicit runtime_error(const string& what_arg);
explicit runtime_error(const char* what_arg);
};
}
```

1 类 runtime_error 定义了作为异常抛出的对象类型，用于报告据推测仅在程序执行时才可检测到的错误。

```
runtime_error(const string& what_arg);
```

- 2 效果：构造一个类 runtime_error 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
runtime_error(const char* what_arg);
```

- 4 效果：构造一个类 runtime_error 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.7 类 range_error [range.error]

```
namespace std {
class range_error : public runtime_error {
public:
explicit range_error(const string& what_arg);
explicit range_error(const char* what_arg);
};
}
```

1 类 range_error 定义了作为异常抛出的对象类型，用于报告内部计算中的范围错误。

```
range_error(const string& what_arg);
```

- 2 效果：构造一个类 range_error 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
range_error(const char* what_arg);
```

- 4 效果：构造一个类 range_error 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.8 类 overflow_error [overflow.error]

```
namespace std {
class overflow_error : public runtime_error {
public:
explicit overflow_error(const string& what_arg);
explicit overflow_error(const char* what_arg);
};
}
```

类 overflow_error 定义了作为异常抛出的对象类型，用于报告算术溢出错误。

```
overflow_error(const string& what_arg);
```

- 2 效果：构造一个类 overflow_error 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
overflow_error(const char* what_arg);
```

- 4 效果：构造一个类 overflow_error 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.2.9 类 underflow_error [underflow.error]

```
namespace std {
class underflow_error : public runtime_error {
public:
explicit underflow_error(const string& what_arg);
explicit underflow_error(const char* what_arg);
};
}
```

类 underflow_error 定义了作为异常抛出的对象类型，用于报告算术下溢错误。

```
underflow_error(const string& what_arg);
```

- 2 效果：构造一个类 underflow_error 的对象。
- 3 后置条件：strcmp(what(), what_arg.c_str()) == 0.

```
underflow_error(const char* what_arg);
```

- 4 效果：构造一个类 underflow_error 的对象。
- 5 后置条件：strcmp(what(), what_arg) == 0.

### 19.3 断言 [assertions]

头文件 <cassert>（如表 42 所述）提供了一个用于记录 C++ 程序断言的宏，以及禁用断言检查的机制。

表 42 — 头文件 <cassert> 概要

| 类型 | 名称 |
| :--- | :--- |
| 宏: assert | |

内容与标准 C 库头文件 <assert.h> 相同。
另请参见：ISO C 7.2.

