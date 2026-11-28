

## 5.3 数值限制

数值类型通常具有平台相关的限制。C++ 标准库在模板 numeric_limits 中提供了这些限制。这些数值限制取代并补充了普通的预处理器 C 常量，这些常量对于整数类型仍可在 <climits> 和 <limits.h> 中使用，对于浮点类型则可在 <cfloat> 和 <float.h> 中使用。数值限制这一新概念有两个优点：首先，它提供了更高的类型安全性。其次，它使程序员能够编写评估这些限制的模板。

本节余下部分将讨论数值限制。不过，请注意，始终最好使用类型的最小保证精度来编写平台无关的代码。这些最小值在表 5.8 中提供。

| 类型 | 最小尺寸 |
| :--- | :--- |
| char | 1 字节（8 位） |
| short int | 2 字节 |
| int | 2 字节 |
| long int | 4 字节 |
| long long int | 8 字节 |
| float | 4 字节 |
| double | 8 字节 |
| long double | 8 字节 |

表 5.8. 内置类型的最小尺寸

### 类 numeric_limits<

您通常使用模板为任何类型一次性实现某项功能。不过，您也可以使用模板提供一个通用接口，并在有用的地方为每个类型实现它。您可以通过提供通用模板的特化来实现这一点。这种技术的典型示例是 numeric_limits，其工作原理如下：

- 通用模板为任何类型提供默认数值：
  ```
  namespace std {
  // general numeric limits as default for any type
  template <typename T>
  class numeric_limits {
  public:
  // by default no specialization for any type T exists
  static constexpr bool is_specialized = false;
  // ... // other members are meaningless for the general template
  }
  }
  ```

19 请注意，“字节”指的是 8 位的八位字节。严格地说，即使是 long int 也可能具有一个至少 32 位的字节。

- 模板的特化为每个数值类型定义数值限制，如下所示：

  ```
  namespace std {
  // numeric limits for int
  // -implementation defined
  template<> class numeric_limits<int> {
  public:
  // yes, a specialization for numeric limits<int> does exist
  static constexpr bool is_specialized = true;

  static constexpr int min() noexcept {
  return -2147483648;
  }
  static constexpr int max() noexcept {
  return 2147483647;
  }
  static constexpr int digits = 31;

  };
  ...
  ```

  在此，is_specialized 被设置为 true，所有其他成员都具有特定类型的数值限制值。

  通用 numeric_limits 模板及其标准特化在头文件 <limits> 中提供。这些特化适用于任何可以表示数值的基本类型：bool、char、signed char、unsigned char、char16_t、char32_t、wchar_t、short、unsigned short、int、unsigned int、long、unsigned long、long long、unsigned long long、float、double 和 long double。20 它们可以轻松地为用户定义的数值类型补充。

  20 char16_t、char32_t、long long 和 unsigned long long 的特化自 C++11 起提供。

  表 5.9 和 5.10 列出了类 numeric_limits<> 的所有成员及其含义。还给出了这些成员适用的相应 C 常量，定义在 <climits>、<limits.h>、<cfloat> 和 <float.h> 中。

  | 成员 | 含义 | C 常量 |
  | :--- | :--- | :--- |
  | `is_specialized` | 类型具有数值限制特化 | |
  | `is_signed` | 类型是有符号的 | |
  | `is_integer` | 类型是整数 | |
  | `is_exact` | 计算不产生舍入误差（对所有整数类型均为 true） | |
  | `is_bounded` | 可表示的值集是有限的（对所有内置类型均为 true） | |
  | `is_modulo` | 两个正数相加可能会回绕到较小的结果 | |
  | `is_iec559` | 符合 IEC 559 和 IEEE 754 标准 | |
  | `min()` | 最小有限值（对于带非规格化的浮点类型，为最小正规格化值；如果 `is_bounded` 或 `is_signed` 则有意义） | `INT_MIN`, `FLT_MIN`, ..., `CHAR_MIN`, ... |
  | `max()` | 最大有限值（如果 `is_bounded` 则有意义） | `INT_MAX`, `FLT_MAX`, ... |
  | `lowest()` | 最大负有限值（如果 `is_bounded` 则有意义；自 C++11 起） | |
  | `digits` | 字符/整数：位数，不包括符号（二进制位） | `CHAR_BIT` |
  | `digits10` | 浮点数：尾数中的基数位数 十进制位数（如果 `is_bounded` 则有意义） | `FLT_MANT_DIG`, ..., `FLT_DIG`, ... |
  | `max_digits10` | 确保不同值始终能够区分所需的十进制位数（对所有浮点类型均有意义；自 C++11 起） | |
  | `radix` | 整数：表示的基数（几乎总是 2） 浮点数：指数表示的基数 | `FLT_RADIX` |
  | `min_exponent` | 基数 radix 的最小负整数指数 | `FLT_MIN_EXP`, ... |
  | `max_exponent` | 基数 radix 的最大正整数指数 | `FLT_MAX_EXP`, ... |
  | `min_exponent10` | 基数 10 的最小负整数指数 | `FLT_MIN_10_EXP`, ... |
  | `max_exponent10` | 基数 10 的最大正整数指数 | `FLT_MAX_10_EXP`, ... |
  | `epsilon()` | 1 与大于 1 的最小值之差 | `FLT_EPSILON`, ... |
  | `round_style` | 舍入方式（参见第 119 页） | |
  | `round_error()` | 最大舍入误差的度量（根据标准 ISO/IEC 10967-1） | |
  | `has_infinity` | 类型具有正无穷的表示 | |
  | `infinity()` | 正无穷的表示（如果可用） | |
  | `has_quiet_NaN` | 类型具有非信号“非数”的表示 | |
  | `quiet_NaN()` | 安静“非数”的表示（如果可用） | |

  | `has_signaling_NaN` | 类型具有信号“非数”的表示 | |
  | `signaling_NaN()` | 信号“非数”的表示（如果可用） | |
  | `has_denorm` | 类型是否允许非规格化值（可变数量的指数位；参见第 119 页） | |
  | `has_denorm_loss` | 精度损失被检测为非规格化损失，而不是不精确结果 | |
  | `denorm_min()` | 最小正非规格化值 | |
  | `traps` | 已实现陷阱 | |
  | `tininess_before` | 在舍入之前检测到微小值 | |

  表 5.10. 类 numeric_limits<> 的成员，第 2 部分

  以下是类型 float 的数值限制的一个可能完全特化，它是平台相关的，并显示了成员的精确签名：

  ```
  namespace std {
  template<> class numeric_limits<float> {
  public:
  //yes, a specialization for numeric limits of float does exist
  static constexpr bool is_specialized = true;

  inline constexpr float min() noexcept {
  return 1.17549435E-38F;
  }
  inline constexpr float max() noexcept {
  return 3.40282347E+38F;
  }
  inline constexpr float lowest() noexcept {
  return -3.40282347E+38F;
  }

  static constexpr int digits = 24;
  static constexpr int digits10 = 6;
  static constexpr int max_digits10 = 9;

  static constexpr bool is_signed = true;
  static constexpr bool is_integer = false;
  static constexpr bool is_exact = false;
  static constexpr bool is_bounded = true;
  static constexpr bool is_modulo = false;
  static constexpr bool is_iec559 = true;
  static constexpr int radix = 2;
  inline constexpr float epsilon() noexcept {
      return 1.19209290E-07F;
  }

  static constexpr float_round_style round_style
      = round_to_nearest;
  inline constexpr float round_error() noexcept {
      return 0.5F;
  }

  static constexpr int min_exponent = -125;
  static constexpr int max_exponent = +128;
  static constexpr int min_exponent10 = -37;
  static constexpr int max_exponent10 = +38;

  static constexpr bool has_infinity = true;
  inline constexpr float infinity() noexcept { return ...; }
  static constexpr bool has_quiet_NaN = true;
  inline constexpr float quiet_NaN() noexcept { return ...; }
  static constexpr bool has_signaling_NaN = true;
  inline constexpr float signaling_NaN() noexcept { return ...; }
  static constexpr float denorm_style = denorm_absent;
  static constexpr bool has_denorm_loss = false;
  inline constexpr float denorm_min() noexcept { return min(); }

  static constexpr bool traps = true;
  static constexpr bool tininess_before = true;
  };
  ```

  请注意，自 C++11 起，所有成员都声明为 constexpr（参见第 3.1.8 节，第 26 页）。例如，您可以在需要编译时表达式的地方使用 max()：

  ```
  static const int ERROR_VALUE = std::numeric_limits<int>::max();
  float a[std::numeric_limits<short>::max()];
  ```

  在 C++11 之前，所有非函数成员都是常量和静态的，因此它们的值可以在编译时确定。然而，函数成员仅是静态的，因此前面的表达式是不可能的。还请注意，在 C++11 之前，未提供 lowest() 和 max_digits10，并且使用空异常规范而不是 noexcept（参见第 3.1.7 节，第 24 页）。

  round_style 的值在表 5.11 中显示。has_denorm 的值在表 5.12 中显示。不幸的是，成员 has_denorm 不被称为 denorm_style。这是因为在标准化过程中，发生了从布尔值到枚举值的晚期更改。但是，您可以将 has_denorm 成员用作布尔值，因为标准

