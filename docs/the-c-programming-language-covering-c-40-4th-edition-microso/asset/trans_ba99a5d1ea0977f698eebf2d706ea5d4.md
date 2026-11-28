

### 10.14.4.3 Dispose 方法

Dispose 方法用于通过将枚举器对象置于 *after* 状态来清理迭代。

- 如果枚举器对象的状态为 *before*，则调用 `Dispose` 会将状态更改为 *after*。
- 如果枚举器对象的状态为 *running*，则调用 `Dispose` 的结果未指定。
- 如果枚举器对象的状态为 *suspended*，则调用 `Dispose`：
  - 将状态更改为 *running*。
  - 执行任何 finally 块，就好像最后执行的 `yield return` 语句是 `yield break` 语句一样。如果这导致异常被抛出并从迭代器主体中传播，则枚举器对象的状态将设置为 *after*，并且异常将传播到 `Dispose` 方法的调用者。
  - 将状态更改为 *after*。
- 如果枚举器对象的状态为 *after*，则调用 `Dispose` 没有任何效果。

### 10.14.5 可枚举对象

当使用迭代器块实现返回可枚举接口类型的函数成员时，调用该函数成员不会立即执行迭代器块中的代码。相反，会创建并返回一个 *可枚举对象*。可枚举对象的 `GetEnumerator` 方法返回一个枚举器对象，该对象封装了迭代器块中指定的代码，并且迭代器块中代码的执行发生在调用可枚举对象的 `MoveNext` 方法时。可枚举对象具有以下特征：

- 它实现 `IEnumerable` 和 `IEnumerable<T>`，其中 `T` 是迭代器的产出类型。
- 它使用传递给函数成员的参数值（如果有）和实例值的副本进行初始化。

可枚举对象通常是编译器生成的可枚举类的实例，该类封装了迭代器块中的代码并实现了可枚举接口，但也可能采用其他实现方法。如果编译器生成了可枚举类，则该类将直接或间接地嵌套在包含函数成员的类中，它将具有 *私有* 可访问性，并且将具有保留给编译器使用的名称（§2.4.2）。

可枚举对象可以实现比上述指定的更多接口。特别是，可枚举对象还可以实现 IEnumerable 和 IEnumerator<T>，使其能够同时充当可枚举对象和枚举器。在这种实现中，第一次调用可枚举对象的 GetEnumerator 方法时，会返回可枚举对象本身。后续调用可枚举对象的 GetEnumerator（如果有）将返回可枚举对象的副本。因此，每个返回的枚举器都有自己的状态，一个枚举器中的更改不会影响另一个。

### 10.14.5.1 GetEnumerator 方法

可枚举对象提供了 IEnumerable 和 IEnumerable<T> 接口的 GetEnumerator 方法的实现。这两个 GetEnumerator 方法共享一个通用实现，该实现获取并返回一个可用的枚举器对象。枚举器对象使用初始化可枚举对象时保存的参数值和实例值进行初始化，但除此之外，枚举器对象的功能如 §10.14.4 中所述。

### 10.14.4.6 实现示例

本节描述了使用标准 C# 构造实现迭代器的一种可能方法。此处描述的实现基于 Microsoft C# 编译器使用的相同原则，但绝不是强制性的实现或唯一可能的实现。

> BILL WAGNER 查看此示例时，请注意，编译器只是在创建如果您要创建自己的嵌套枚举器类时会生成的所有代码。迭代器方法使您免于大量重复工作，并提高了代码的可读性。

以下 Stack<T> 类使用迭代器实现其 GetEnumerator 方法。迭代器按从顶到底的顺序枚举堆栈的元素。

```
using System;
using System.Collections;
using System.Collections.Generic;

class Stack<T> : IEnumerable<T>
{
    T[] items;
    int count;
```

## 10. 类

```
public void Push(T item)
{
    if (items == null)
    {
        items = new T[4];
    }
    else if (items.Length == count)
    {
        T[] newItems = new T[count * 2];
        Array.Copy(items, 0, newItems, 0, count);
        items = newItems;
    }
    items[count++] = item;
}

public T Pop()
{
    T result = items[--count];
    items[count] = default(T);
    return result;
}

public IEnumerator<T> GetEnumerator()
{
    for (int i = count - 1; i >= 0; --i) yield return items[i];
}
}
```

GetEnumerator 方法可以转换为编译器生成的枚举器类的实例化，该类封装了迭代器块中的代码，如以下示例所示：

```
class Stack<T>: IEnumerable<T>
{
    ...

    public IEnumerator<T> GetEnumerator() {
        return new __Enumerator1(this);
    }
}

class __Enumerator1: IEnumerator<T>, IEnumerator
{
    int __state;
    T __current;
    Stack<T> __this;
    int __i;

    public __Enumerator1(Stack<T> __this) {
        this.__this = __this;
    }

    public T Current {
        get { return __current; }
    }

    object IEnumerator.Current {
        get { return __current; }
    }

    public bool MoveNext() {
        switch (__state) {
            case 1: goto _state1;
            case 2: goto _state2;
        }
        i = _this.count - 1;
_loop:
        if (i < 0) goto _state2;
        _current = _this.items[i];
        result = true;
        return true;
_state1:
        --i;
        goto _loop;
_state2:
        __state = 2;
        return false;
    }

    public void Dispose() {
        __state = 2;
    }

    void IEnumerator.Reset() {
        throw new NotSupportedException();
    }
}
}
```

在前述转换中，迭代器块中的代码被转换为状态机，并放置在枚举器类的 MoveNext 方法中。此外，局部变量 i 被转换为枚举器对象中的字段，以便它可以在 MoveNext 的多次调用之间继续存在。

以下示例打印 1 到 10 整数的简单乘法表。示例中的 FromTo 方法返回一个可枚举对象，并使用迭代器实现。

```
using System;
using System.Collections.Generic;
class Test
{
    static IEnumerable<int> FromTo(int from, int to)
    {
        while (from <= to) yield return from++;
    }
}

static void Main()
{
    IEnumerable<int> e = FromTo(1, 10);
    foreach (int x in e)
    {
        foreach (int y in e)
        {
            Console.Write("{0,3} ", x * y);
            Console.WriteLine();
        }
    }
}
```

FromTo 方法可以转换为编译器生成的可枚举类的实例化，该类封装了迭代器块中的代码，如以下示例所示：

```
using System;
using System.Threading;
using System.Collections;
using System.Collections.Generic;

class Test
{
    ...
    static IEnumerable<int> FromTo(int from, int to) {
        return new _Enumerable1(from, to);
    }

    class _Enumerable1:
        IEnumerable<int>, IEnumerable,
        IEnumerator<int>, IEnumerator
    {
        int _state;
        int _current;
        int _from;
        int _to;
        int i;

        public _Enumerable1(int _from, int to) {
            this._from = _from;
            this._to = to;
        }

        public IEnumerator<int> GetEnumerator() {
            _Enumerable1 result = this;
            if (Interlocked.CompareExchange(ref _state, 1, 0) != 0) {
                result = new _Enumerable1(_from, to);
                result._state = 1;
            }
            result._from = result._from;
            return result;
        }

        IEnumerator IEnumerable.GetEnumerator() {
            return (IEnumerator)GetEnumerator();
        }

        public int Current {
            get { return _current; }
        }

        object IEnumerator.Current {
            get { return _current; }
        }

        public bool MoveNext() {
            switch (_state) {
            case 1:
                if (__from > _to) goto case 2;
                _current = __from++;
                _state = 1;
                return true;
            case 2:
                _state = 2;
                return false;
            default:
                throw new InvalidOperationException();
            }
        }

        public void Dispose() {
            _state = 2;
        }

        void IEnumerator.Reset() {
            throw new NotSupportedException();
        }
    }
}
```

可枚举类同时实现了可枚举接口和枚举器接口，使其能够同时充当可枚举对象和枚举器。第一次调用 GetEnumerator 方法时，会返回可枚举对象本身。后续调用可枚举对象的 GetEnumerator（如果有）将返回可枚举对象的副本。因此，每个返回的枚举器都有自己的状态，一个枚举器中的更改不会影响另一个。Interlocked.CompareExchange 方法用于确保线程安全操作。

from 和 to 参数被转换为可枚举类中的字段。因为 from 在迭代器块中被修改，所以引入了一个额外的字段 __from 来保存每个枚举器中传递给 from 的初始值。

如果在 __state 为 0 时调用 MoveNext 方法，则会引发 InvalidOperationException。这可以防止在不先调用 GetEnumerator 的情况下将可枚举对象用作枚举器对象。

