

- 如果表达式的类型 X 是数组类型，则存在从 X 到 System.Collections.IEnumerable 接口的隐式引用转换（因为 System.Array 实现了此接口）。集合类型是 System.Collections.IEnumerable 接口，枚举器类型是 System.Collections.IEnumerator 接口，元素类型是数组 X 的元素类型。

- 如果表达式的类型 X 是 dynamic，则存在从 expression 到 System.Collections.IEnumerable 接口的隐式转换（§6.1.8）。集合类型是 System.Collections.IEnumerable 接口，枚举器类型是 System.Collections.IEnumerator 接口。如果将 var 标识符作为局部变量类型，则元素类型是 dynamic；否则，它是 object。

- 否则，确定类型 X 是否具有适当的 GetEnumerator 方法：

  - 对类型 X 执行标识符为 GetEnumerator 且无类型参数的成员查找。如果成员查找未产生匹配项，或产生歧义或不是方法组的匹配项，则按下文所述检查可枚举接口。建议：如果成员查找产生的结果不是方法组或无匹配项，则发出警告。

> **埃里克·利佩特** 这种“基于模式”的方法之所以被指定，是为了在泛型 IEnumerable<T> 可用之前，集合作者能够为其枚举器对象提供更强的类型标注。
>
> 非泛型 IEnumerable 的实现总是会对整数集合的每个成员进行装箱，因为 Current 属性的返回类型是 object。整数集合的提供者可以提供非接口的 GetEnumerator、MoveNext 和 Current 实现，使得 Current 返回未装箱的整数。
>
> 当然，在拥有泛型 IEnumerable<T> 的世界中，所有这些努力都变得不再必要。绝大多数被迭代的集合都将实现此接口。

  - 使用生成的方法组和空参数列表执行重载决议。如果重载决议没有适用方法，产生歧义，或产生单个最佳方法但该方法是静态或非公共的，则按下文所述检查可枚举接口。建议：如果重载决议产生的结果不是明确的公共实例方法或没有适用方法，则发出警告。

  - 如果 GetEnumerator 方法的返回类型 E 不是类、结构或接口类型，则产生错误且不再执行后续步骤。

  - 对 E 执行标识符为 Current 且无类型参数的成员查找。如果成员查找未产生匹配项，结果为错误，或结果不是允许读取的公共实例属性，则产生错误且不再执行后续步骤。

  - 对 E 执行标识符为 MoveNext 且无类型参数的成员查找。如果成员查找未产生匹配项，结果为错误，或结果不是方法组，则产生错误且不再执行后续步骤。

  - 对方法组和空参数列表执行重载决议。如果重载决议没有适用方法，产生歧义，或产生单个最佳方法但该方法是静态或非公共的，或其返回类型不是 bool，则产生错误且不再执行后续步骤。

  - 集合类型是 X，枚举器类型是 E，元素类型是 Current 属性的类型。

- 否则，检查可枚举接口：

  - 如果存在且仅存在一个类型 T，使得从 X 到接口 System.Collections.Generic.IEnumerable<T> 存在隐式转换，则集合类型是此接口，枚举器类型是接口 System.Collections.Generic.IEnumerator<T>，元素类型是 T。

  - 否则，如果存在多个此类类型 T，则产生错误且不再执行后续步骤。

  - 否则，如果从 X 到 System.Collections.IEnumerable 接口存在隐式转换，则集合类型是此接口，枚举器类型是接口 System.Collections.IEnumerator，元素类型是 object。

  - 否则，产生错误且不再执行后续步骤。

> **彼得·塞斯托夫** 遗憾的是，foreach 语句的编译时处理意味着它相当是动态类型的。例如，对于任意非密封类 C 和接口 I，以下代码在类型上是正确的，且不会导致编译器警告或错误：
>
> ```
> C[] xs = ...;
> foreach (I x in xs)
> ...
> ```
>
> 事实上，我最近刚刚掉进这个陷阱：从类 C 的接口列表中移除一个看似无关的接口 I。项目在构建阶段没有错误，但在运行时应用程序因 InvalidCastException 崩溃，因为我忽略了几个 foreach 语句。实际上，这种行为是可以预期的，因为可能存在实现接口 I 的 C 的某个子类。也许更令人惊讶的是，在前面的代码中可以交换 I 和 C，结果相同。

如果上述步骤成功，则明确地产生集合类型 C、枚举器类型 E 和元素类型 T。形式为

```
foreach (V v in x) embedded-statement
```

的 foreach 语句将展开为：

```
{
    E e = ((C)(x)).GetEnumerator();
    try {
        while (e.MoveNext()) {
            v = (V)e.Current;
            embedded-statement
        }
    }
    finally {
        ... // Dispose of e
    }
}
```

变量 e 对表达式 x、嵌入语句或程序的任何其他源代码均不可见且不可访问。变量 v 在嵌入语句中是只读的。如果从 T（元素类型）到 V（foreach 语句中的局部变量类型）没有显式转换（§6.2），则产生错误且不再执行后续步骤。如果 x 的值为 null，则在运行时抛出 System.NullReferenceException。

> **马雷克·萨法尔** foreach 语句是语言演进的经典示例。C# 1.0 没有泛型 IEnumerable<T>，必须从元素类型到局部变量使用显式转换。C# 2.0 引入了带有泛型类型元素的 foreach 语句的泛型版本。C# 3.0 通过引入隐式类型迭代变量，将此结构带回了本应在开始时所在的位置，这将显式转换更改为隐式转换，并避免执行期间出现任何 InvalidCastException。

实现可以以不同的方式实现给定的 foreach 语句——例如，出于性能原因——只要行为与上述展开保持一致。

finally 块的主体根据以下步骤构建：

- 如果从 E 到 System.IDisposable 接口存在隐式转换，则

  - 如果 E 是非可空值类型，则 finally 子句展开为以下语义等价形式

```
finally {
    ((System.IDisposable)e).Dispose();
}
```

  - 否则，finally 子句展开为以下语义等价形式

```
finally {
    if (e != null) ((System.IDisposable)e).Dispose();
}
```

但如果 E 是值类型，或实例化为值类型的类型参数，则将 e 强制转换为 System.IDisposable 不会导致装箱。

- 否则，如果 E 是密封类型，则 finally 子句展开为空块：

```
finally {
}
```

- 否则，finally 子句展开为

```
finally {
    System.IDisposable d = e as System.IDisposable;
    if (d != null) d.Dispose();
}
```

局部变量 d 对任何用户代码均不可见且不可访问。特别是，它不会与任何作用域包含 finally 块的其他变量冲突。

> **乔恩·斯基特** foreach 语句处置其迭代器的事实使得 C# 2.0 中的迭代器块比原本更有用得多：获取资源以进行迭代，然后在迭代器耗尽或调用者因某种原因跳出循环时处置该资源，这完全合理。

