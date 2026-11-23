


> 创建哈希集后，它会被保存在闭包中，因为新创建的 Lambda 表达式会用到它。如果你需要复习闭包，请参见第 6 章。

下面是基于列表查找相同方法的点旋转示例的函数式解决方案：

```
static Func<PointF, Func<double, PointF>> CreateFunctionalRotator() {
    Func<double, double> toRad = x => x * Math.PI / 180.0;
    Func<double, double, double> toDeg = x => x * (Math.PI / 180.0);

    float[] sines = Functional.InitArray<float>(360,
        i => (float) Math.Sin(toRad(i)));

    float[] cosines = Functional.InitArray<float>(360,
        i => (float) Math.Cos(toRad(i)));

    Func<int, int> normalize = v => ((v % 360) + 360) % 360;
    Func<int, float> sin = v => sines[normalize(v)];
    Func<int, float> cos = v => cosines[normalize(v)];
    Func<float, float> square = x => x * x;

    return p => a => {
        double polarLength = Math.Sqrt(square(p.X) + square(p.Y));
        double polarAngle = toDeg(Math.Atan2(p.Y / p.X));
        int newAngleInt = (int) Math.Round(polarAngle + a);
        float cartesianX = (float) polarLength * cos(newAngleInt);
        float cartesianY = (float) polarLength * sin(newAngleInt);
        return new PointF(cartesianX, cartesianY);
    };
}
```

本示例大量使用函数式方法，正如面向对象代码一路走向那个方向一样。当然你可以组合策略，但这些示例呈现了最大可能的差异。

首先，该函数创建几个局部元素：辅助函数和查找数组。Functional 类中的辅助函数 InitArray<T> 用于初始化查找数组。这是一个高阶函数，它创建特定类型（由泛型参数决定）和特定长度的数组，并通过将索引传递给用于元素初始化的函数来初始化所有数组值。

在构建完所有辅助元素后，该函数创建一个新函数，该函数以点和角度作为参数。该函数执行与类 PointRotator 相同的计算，但它使用本地定义的辅助函数来完成工作。这些辅助函数由编译器存储在闭包中，因此当新构建的函数返回给调用者时，它们仍然可用。以下是使用 CreateFunctionalRotator 的方法：

```
var rotate = CreateFunctionalRotator();

Console.WriteLine(rotate(new PointF(4, 3))(3));
Console.WriteLine(rotate(new PointF(10, 25))(74));
```

## 记忆化

记忆化是一种缓存函数调用之前返回值的技术。这取决于参数，并假设函数是引用透明的。内部记忆化和外部记忆化之间存在区别；本章将对两者进行解释。

> 引用透明性，或函数纯度，意味着函数对使用同一组参数的每次调用都返回相同的值，并且函数没有副作用。如果你想复习这个主题，请参见第 3 章。

你可能在过去实现过内部记忆化或其某些变体。下面是一个简单的函数：

```
static int SquareSimple(int x) {
    return x * x;
}
```

该函数是纯函数，因此是记忆化的候选者。在这样做之前，你应该考虑以下几点：

- 使用该函数的算法应该大量使用它。记忆化涉及开销，除非该函数将被多次调用，否则保持原样更高效。
- 函数被调用时的参数也很重要，原因相同。如果不太可能用相同的参数多次调用该函数，则记忆化会带来开销但没有好处。
- 该函数在本质上应该足够复杂。实际上，像对整数值求平方这样的简单操作非常快，以至于记忆化无法提供任何好处。

下面是应用内部记忆化的该函数的一个版本：

```
static Dictionary<int, int> squareInternalMemory;

...

private static int SquareInternalMemoized(int x) {
    if (squareInternalMemory == null)
        squareInternalMemory = new Dictionary<int, int>();
    if (squareInternalMemory.ContainsKey(x)) {
        int result = x * x;
        squareInternalMemory[x] = result;
        return result;
    }
    return squareInternalMemory[x];
}
```

该函数现在使用一个将参数映射到结果的字典。会执行检查，以查看给定输入参数的结果值是否已在字典中，如果找不到，则进行计算。如果值已在字典中，则立即返回。

> 通常建议使用方法 Dictionary<K, V>.TryGetValue，而不是前面代码片段中分别调用 ContainsKey 和索引器访问。鉴于字典实现的性能特征（其内部使用数组存储），这是一个合理的建议。另一方面，Dictionary 类遵循设计准则，提倡命名与实现细节独立——换句话说，在与名为 Dictionary 的类交互时，你不应该考虑它内部的工作原理。
>
> 在本书示例以及 FCSLib 中，偶尔会为了清晰起见使用先调用 ContainsKey，然后再进行单独索引器访问的方法。它所能实现的代码结构远比 out 参数与 TryGetValue 调用的组合要好得多，因此潜在的性能影响被忽略了。不言而喻，你可能有不同的优先级，或者你的实际实现可能需要使用 TryGetValue，甚至需要 Dictionary 的替代方案。

这种模式非常简单，但在内部应用它非常重复。需要在函数外部有一个字段来存储字典，如果一个类有多个方法使用内部记忆化，那么生成的代码量会降低类的可读性和可维护性。为了改善这种情况，FCSLib 提供了几个类，提供围绕记忆化的通用功能。由于模式仍然相同，下面的示例在解释 API 方面很有帮助：

```
static int SquareInternalAutoMemoized(int x) {
	var memory = Memoizer<int, int>.GetMemory("SquareInternalAutoMemoized");
	if (!memory.HasResultFor(x)) {
		int result = x * x;
		memory.Remember(x, result);
		return result;
	}
	return memory.ResultFor(x);
}
```

类 Memoizer<P, R> 是主入口点，它接受两个泛型参数，分别对应函数的参数类型和返回类型。GetMemory 函数需要一个键，该键在其作用域内必须是唯一的——示例代码中使用了函数名，尽管在类被大量使用的情况下，使用完整的命名空间、类名和函数名可能更明智。

GetMemory 返回一个 IMemory<P, R>，其默认实现封装了一个 Dictionary<P, R>。

可以为当前函数自动创建键，例如使用以下代码行：

```
var mInfo = MethodInfo.GetCurrentMethod();
var key = mInfo.DeclaringType.FullName + mInfo.Name;
```

不幸的是，这种方法分析堆栈帧，因此可能是严重的性能杀手——这里这并不是最重要的问题，因为记忆化很少出现在性能至关重要的场景中。更重要的是，辅助函数只会让分析堆栈的过程变得更加复杂。如果你想走这条路，省去为每个方法想出键的麻烦，请随意，但出于这些原因，这种方法在 FCSLib 中未被采用。

内部记忆化过的函数永远无法在没有记忆化的情况下使用。正如你所见，有关记忆化的赞成和反对理由与使用该函数的算法有关——换句话说，它们取决于函数无法控制的外部情况。使用内部记忆化是一种相当静态的方法。

解决这个问题的办法是外部记忆化。这意味着，与其更改函数实现本身，不如将记忆化参数和返回值的模式包装在一个未采用任何此类方法实现的函数周围。可以构建一个辅助函数来执行此包装：

```
static Func<P, R> Memoize<P, R>(this Func<P, R> f) {
    var memory = new Dictionary<P, R>();
    return arg => {
        if (!memory.ContainsKey(arg))
            memory[arg] = f(arg);
        return memory[arg];
    };
}
```

Memoize 接受一个函数参数，并返回完全相同类型的新函数。这个新函数首先查询内存，通常实现与你之前看到的内部记忆化完全相同的模式。在这种情况下，内存存储在闭包中，因此不再需要外部内存。

在 Memoize 的定义中也可以使用 Memoizer 辅助类，FCSLib 的实现正是如此。事实上，有两个重载，其中一个会为传入的（可能是匿名的）函数自动构建键：

```
static Func<P, R> Memoize<P, R>(this Func<P, R> f, string memoryKey) {
    return arg => {
        var memory = Memoizer<P, R>.GetMemory(memoryKey);
        if (!memory.HasResultFor(arg))
            memory.Remember(arg, f(arg));
        return memory.ResultFor(arg);
    };
}
```

