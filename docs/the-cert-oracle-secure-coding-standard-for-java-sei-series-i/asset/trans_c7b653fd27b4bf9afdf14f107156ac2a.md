

```
float i = Float.MIN_VALUE;
float j = Float.MAX_VALUE;
short b = (short) i;
short c = (short) j;
```

最小和最大浮点值被转换为最小和最大整数值（分别为 0x80000000 和 0x7FFFFFFF）。生成的短整型值是这些值的低 16 位（0x0000 和 0xFFFF）。生成的最终值（0 和 -1）可能出乎意料。

## 合规解决方案（浮点型转整型）

此合规解决方案在转换为目标整数类型之前，会对 i 和 j 变量进行范围检查。由于两个值均超出 short 的有效范围，此代码将始终抛出 ArithmeticException。

```
float i = Float.MIN_VALUE;
float j = Float.MAX_VALUE;
if ((i < Short.MIN_VALUE) || (i > Short.MAX_VALUE) ||
    (j < Short.MIN_VALUE) || (j > Short.MAX_VALUE)) {
  throw new ArithmeticException("Value is out of range");
}

short b = (short) i;
short c = (short) j;
// other operations
```

## 不合规代码示例（double 转 float 转换）

此不合规代码示例中的缩小原始类型转换既会导致数值大小的丢失，也会导致精度的丢失。因为 Double.MAX_VALUE 大于 Float.MAX_VALUE，c 接收到的值为无穷大；因为 Double.MIN_VALUE 小于 Float.MIN_VALUE，b 接收到的值为 0。

```
double i = Double.MIN_VALUE;
double j = Double.MAX_VALUE;
float b = (float) i;
float c = (float) j;
```

## 合规解决方案（double 转 float 转换）

此合规解决方案在进行转换之前，会对 i 和 j 执行范围检查。由于两个值均超出 float 的有效范围，此代码将始终抛出 ArithmeticException。

```
double i = Double.MIN_VALUE;
double j = Double.MAX_VALUE;
if (((i < Float.MIN_VALUE) || (i > Float.MAX_VALUE)) ||
    ((j < Float.MIN_VALUE) || (j > Float.MAX_VALUE))) {
  throw new ArithmeticException ("Value is out of range");
}

float b = (float) i;
float c = (float) j;
// other operations
```

## 例外

NUM12-EX0：Java 的缩小转换定义明确且可移植。缩小对整型的影响可以在代码中轻松复现；然而，缩小对浮点类型以及浮点类型与整型之间的影响无法轻松表示。知识丰富的程序员可能会在输出既符合预期又合理的上下文中，故意应用涉及浮点类型的缩小转换。因此，当代码中包含同时记录缩小转换的使用及预期截断的注释时，允许进行缩小转换。合适的注释可能如下所示：

```
// Deliberate narrowing cast of i; possible truncation OK
```

此例外不允许在整型之间进行不带范围检查的缩小转换。以下代码示例演示了如何在不需要范围检查的情况下，从 long 执行显式缩小到 int。

```
long value = /* initialize */;
int i = (int) (value % 0x100000000); // 2^32
```

范围检查是不必要的，因为缩小转换中通常隐式的截断已被显式化。编译器会优化掉该操作，因此不会产生性能损耗。

类似操作可用于转换为其他整型。

## 风险评估

将数值转换为较窄的类型可能会导致与数值的符号和大小相关的信息丢失。因此，数据可能被错误表示或误解。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM12-J | 低 | 不大 | 中等 | P2 | L3 |

## 自动化检测

对整型进行缩小转换的自动化检测比较直接。确定此类转换是否正确反映了程序员的意图在一般情况下是不可行的。启发式警告可能会有所帮助。

## 相关指南

| 标准 | 指南 |
|---|---|
| CERT C 安全编码标准 | INT31-C. 确保整数转换不会导致数据丢失或被误解 |
| | FLP34-C. 确保浮点转换在新类型的范围内 |
| CERT C++ 安全编码标准 | INT31-CPP. 确保整数转换不会导致数据丢失或被误解 |
| | FLP34-CPP. 确保浮点转换在新类型的范围内 |
| ISO/IEC TR 24772:2010 | 数值转换错误 [FLC] |
| MITRE CWE | CWE-681. 数值类型之间的不正确转换 CWE-197. 数值截断错误 |

## 参考文献

- [Harold 1999]
- [JLS 2005] 85.1.3. 缩小原始类型转换

## NUM13-J. 避免在将原始整数转换为浮点数时丢失精度

原始类型上的以下 19 种特定转换称为扩大原始类型转换：

- byte 到 short、int、long、float 或 double
- short 到 int、long、float 或 double

- char 到 int、long、float 或 double
- int 到 long、float 或 double
- long 到 float 或 double
- float 到 double

从 int 或 long 转换为 float，或从 long 转换为 double，可能会导致精度丢失（最低有效位丢失）。在这些情况下，生成的浮点值是使用 IEEE 754 最近舍入模式对整数值进行舍入后的版本。尽管存在此类精度丢失，JLS 仍要求转换和舍入静默发生，即不抛出任何运行时异常。有关更多信息，请参阅 JLS，§5.1.2，“扩大原始类型转换” [JLS 05]。从小于 int 的整型转换为浮点类型，以及从 int 转换为 double，绝不会导致精度丢失。因此，程序必须确保从 int 或 long 转换为浮点类型，或从 long 转换为 double，不会导致所需精度的丢失。请注意，从 float 转换为 double 也可能丢失有关转换值整体大小的信息。有关更多信息，请参阅规则 NUM06-J。

## 不合规代码示例

在此不合规代码示例中，两个相同的大整数字面量作为参数传递给 subFloatFromInt() 方法。第二个参数被强制转换为 float，再强制转换回 int，并从 int 类型的值中减去。结果作为 int 类型的值返回。

由于精度丢失，此方法可能会产生意外结果。在 FP-strict 模式下，float 类型的值具有 23 位尾数、1 位符号位和 8 位指数。有关 FP-strict 模式的更多信息，请参阅 NUM06-J。指数允许 float 类型表示比 int 类型更大的范围。然而，23 位尾数意味着 float 仅支持精确表示那些表示范围在 23 位以内的整数；float 仅支持对该范围外的整数进行近似表示。

```
strictfp class WideSample {
    public static int subFloatFromInt(int op1, float op2) {
        return op1 - (int)op2;
    }

    public static void main(String[] args) {
        int result = subFloatFromInt(1234567890, 1234567890);
        // This prints -46, and not 0 as may be expected
        System.out.println(result);
    }
}
```

请注意，从 long 转换为 float 或 double 也可能导致类似的精度丢失。

## 合规解决方案（ArithmeticException）

此合规解决方案对整数参数（op1）进行范围检查，以确保其可以表示为 float 类型的值而不会丢失精度。

```java
strictfp class WideSample {
    public static int subFloatFromInt(int op1, float op2)
        throws ArithmeticException {
        // The significand can store at most 23 bits
        if ((op1 > 0x007FFFFF) || (op1 < -0x800000)) {
            throw new ArithmeticException("Insufficient precision");
        }
        return op1 - (int)op2;
    }

    public static void main(String[] args) {
        int result = subFloatFromInt(1234567890, 1234567890);
        System.out.println(result);
    }
}
```

在此示例中，subFloatFromInt() 方法抛出 ArithmeticException。这种带有适当范围检查的通用方法，可用于从 long 转换为 float 或 double。

## 合规解决方案（更宽类型）

此合规解决方案接受 double 类型的参数，而不是 float 类型的参数。在 FP-strict 模式下，double 类型的值具有 52 位尾数、1 位符号位和 11 位指数。int 及更窄类型的整数值可以转换为 double 而不会丢失精度。

```java
strictfp class WideSample {
    public static int subDoubleFromInt(int op1, double op2) {
        return op1 - (int)op2;
    }

    public static void main(String[] args) {
```

