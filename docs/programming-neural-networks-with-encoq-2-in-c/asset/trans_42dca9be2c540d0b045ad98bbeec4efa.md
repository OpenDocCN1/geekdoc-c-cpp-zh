

针对特定输入字段。这样的输出字段被视为合成字段。合成字段将在本节后面讨论。

Encog目前支持两种类型的输出字段。分组字段与其他输出字段分组在一起。组内成员的值相互影响。非分组字段独立运作。在本节中，您将了解分组和非分组字段。我们将从字段组开始。

## 了解字段组

Encog支持的多个输出字段可以属于字段组。字段组是与组对象关联的对象集合。任何组对象都必须是实现 IFieldGroup 接口的类。分组字段不独立运作。组内的其他分组字段会影响组中单个字段的值。

## 使用 OutputFieldMultiplicative

OutputFieldMultiplicative 对象实现了使用乘法归一化的分组字段。由于乘法归一化是分组的，单个分组字段的值将相互影响。以下代码展示了如何使用乘法归一化设置三个不同的输出字段。

```
MultiplicativeGroup group = new MultiplicativeGroup();
norm.AddOutputField(new OutputFieldMultiplicative(group,a));
norm.AddOutputField(new OutputFieldMultiplicative(group,b));
norm.AddOutputField(new OutputFieldMultiplicative(group,c));
```

乘法归一化算法确保所有分组字段都在 -1 到 +1 的范围内。此外，它确保它们的向量长度定义为 1。向量长度是平方和的平方根，如公式 6.3 所示。

## 公式 6.3：乘法归一化的向量长度计算

![](img/ca527e33755705ea7936d7eb25387bb5_176_0.png)

上述公式本质上对每个分组字段的值进行平方。得到的长度是这些单独平方值之和的平方根。然后我们将每个字段值除以该长度，如公式 6.4 所示。

## 公式 6.4：每个值的乘法归一化

\(\hat{x}_i = \frac{x_i}{l}, i = 0, ..., n - 1\)

乘法归一化类型对于向量量化非常有用。乘法归一化的一个问题是，它完全忽略了输入字段的符号。这是因为每个输入都被平方了。因此，Z轴归一化常被用来替代乘法归一化。

## 使用 OutputFieldZAxis

Z轴归一化也常与自组织映射一起使用。Encog 使用 **OutputFieldZAxis** 类实现 Z轴归一化。Z轴归一化与乘法归一化实现相同的目标，即使分组字段的向量长度为 1。以下代码展示了如何设置三个输入字段以使用 Z轴归一化进行归一化。

```
ZAxisGroup group = new ZAxisGroup();
norm.AddOutputField(new OutputFieldZAxis(group,a));
norm.AddOutputField(new OutputFieldZAxis(group,b));
norm.AddOutputField(new OutputFieldZAxis(group,c));
norm.AddOutputField(new OutputFieldZAxisSynthetic(group));
```

从上述代码中您应该注意到，输入和输出字段的数量不相同。Z轴归一化始终会比提供给它的输入字段多一个输出字段。这个额外的输出字段使用 **OutputFieldZAxisSynthetic** 类，称为合成字段。

要执行 Z轴归一化，需要计算一个归一化因子。该因子使用公式 6.5 计算。

## 公式 6.5：Z轴归一化因子

```
$f = \frac{1}{\sqrt{n}}$
```

归一化因子与实际数据独立计算。这使得数据的符号得以保留。然后将该因子应用于每个分组字段。此步骤在公式 6.6 中执行。

## 公式 6.6：使用 Z轴归一化因子进行归一化

```
$\mathcal{X}_i = f x_i, i = 0, ..., n - 1$
```

现在必须计算合成字段。Z轴归一化由此得名。这个额外字段被视为一个额外轴，就像计算机图形学中用于在二维显示器上呈现三维效果的虚拟 Z轴一样。合成字段使用公式 6.7 计算。

## 公式 6.7：Z轴合成字段

```
$s = f \sqrt{n - 1^2}$
```

当需要一致的向量长度时，应使用 Z轴归一化或乘法归一化。Z轴归一化通常比乘法归一化是更好的选择。乘法归一化可能优于 Z轴归一化的少数情况之一是，当所有输入字段都接近零时。在这种情况下，合成字段可能会主导它们。

## 使用 OutputFieldDirect

**OutputFieldDirect** 是一个非常简单的字段类，它只是将输入字段直接传递到输出。不执行归一化。以下代码展示了如何设置直接输出字段。

```
norm.AddOutputField(new OutputFieldDirect(inputField));
```

当输入字段已经过归一化或已在可接受范围内时，直接输出字段非常有用。

## 使用 OutputFieldRangedMapped

**OutputFieldRangedMapped** 字段对象允许将输入字段映射到特定范围。通常选择的范围是接近 -1 到 +1 或 0 到 +1 的范围。以下代码行展示了如何使用 **OutputFieldRangedMapped**。

```
norm.AddOutputField(
    new OutputFieldRangeMapped(inputField,0.0,1.0));
```

在上述代码中，字段 **InputField** 被映射到 0.0 到 1.0 之间的范围。这是最常用的神经网络归一化技术之一。

## 使用 OutputFieldEncode

**OutputFieldEncode** 字段对象允许将输入字段的不同范围映射到输出字段值。以下代码展示了此字段类型的典型设置。

```
OutputFieldEncode encode = new OutputFieldEncode(inputField);
encode.AddRange(0, 999, 0.1);
encode.AddRange(1000, 1999, 0.2);
encode.AddRange(2000, 2999, 0.3);
encode.CatchAll = 0.5;
```

这里您看到一个编码字段，它将对三个不同的范围进行编码。此代码还包含一个“兜底”值。如果输入字段在 0 到 999 之间，输出值将为 0.1。同样，如果输入字段在其他两个范围之间，输出将为 0.2 或 0.3。如果输入字段不匹配提供的任何范围，输出将为“兜底”值 0.5。如果未提供“兜底”值，则“兜底”默认为零。**OutputFieldEncode** 字段比 **OutputFieldRangeMapped** 字段提供更精确的控制；但是，范围需要手动定义。

## 使用 OutputOneOf

将要考察的最后两种输出字段类型用于编码标称值。标称值表示集合成员身份。本章后面我们将查看一个示例程序，该程序试图预测样本土地上将生长的树木类型。这种树木类型是标称值，因为从被调查土地中采样了七种不同的树木类型。

如前所述，该组在神经网络中有两种不同的表示方式。这两种方法称为 one-of-n 和等边归一化。有关 one-of-n 和等边归一化之间差异的更多信息，请参阅本章前面的材料。

在 Encog 中实现 one-of-n 编码请使用 **OutputOneOf** 类。以下代码行演示了如何设置 one-of-n 编码。

```
OutputOneOf outType = new OutputOneOf(1.0, 0.0);
outType.AddItem(coverType, 1);
outType.AddItem(coverType, 2);
outType.AddItem(coverType, 3);
outType.AddItem(coverType, 4);
outType.AddItem(coverType, 5);
outType.AddItem(coverType, 6);
outType.AddItem(coverType, 7);
norm.AddOutputField(outType, true);
```

并非所有输出字段对象都创建单个输出字段。上述代码实际上会创建七个输出字段。如果该项是某个集合的成员，则相应的输出字段值为 1.0，否则为 0.0。这两个值由创建名为 outType 的 **OutputOneOf** 对象的构造函数指定。

## 使用 OutputEquilateral

要使用等边归一化，应使用 **OutputEquilateral** 类。以下代码行展示了如何设置 **OutputEquilateral** 输出字段集。

