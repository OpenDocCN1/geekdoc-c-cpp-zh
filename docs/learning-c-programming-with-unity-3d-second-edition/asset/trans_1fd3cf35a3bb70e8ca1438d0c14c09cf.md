
int 是 -2,147,483,648 到 2,147,483,647 之间的数字。请注意，负数比正数多一个；我们稍后会看到原因。uint 或无符号 int 是 0 到 4,294,967,295 之间的数字。要得到这些数字，最后一位是唯一控制数字符号的位。

所以普通数学运算符按预期工作，但当我们达到这些数字的极限时，会出现一种有趣的行为。

```csharp
int max = 2147483647;
Debug.Log(max);
// 2147483647
```

```csharp
max += 1;
Debug.Log(max);
// -2147483648
```

通常，你可能期望 max 打印出 2147483648；然而，我们得到的是 -2147483648，一个负数。int 还有一个无符号版本，称为 uint，其中 u 代表 unsigned。

```csharp
uint umax = 4294967295;
Debug.Log(umax);
// 4294967295
```

```csharp
umax += 1;
Debug.Log(umax);
// 0
```

从 4294967295 开始对无符号 int 加 1，结果为 0。当 umax 被赋值为 4294967295 时，你可以想象 32 个 1 填满 32 位数字。当我们加 1 时，它们会进位，结果变成 32 个 0。因此，计算机中的数字，因为是二进制，表现得很奇怪。这是计算的一个简单而尴尬的事实。在一个小例子中，我们不看 32 个数字，而只看几个数位。

4 位数字 0000，有时称为半字节，最初是四个数位的集合。如果我们加 1，得到 0001，然后 1 向左移动；当我们再加 1 时，得到 0010，即 2。请记住，第二个数位是 2。

再加 1，得到 0011，即 1 + 2 或 2^0 + 2^1，所以是 3。再加 1，得到 0100；前两个数位被重置，1 再次向左移动，所以是 4。再加 1，得到 0101，即 1 + 4。继续加 1，得到 0110；再加 1，得到 0111，即 1 + 2 + 4，也就是 7。

最后，再加 1，得到 1000，这是 8 的最后一个数位。这个过程一直持续到得到 1111，按照再加 1 的模式，1 会被推向右边，但没有空间了，所以得到 0000。4 位数字已经溢出。使用 4 位数字，范围是 0 到 15。如果是有符号 4 位数字，范围是 -7 到 7。

使用 2^0 + 2^1 + 2^2 + ... 进行计数的整套方法发明于 1679 年。一位名叫戈特弗里德·威廉·冯·莱布尼茨的数学家创造了这套系统。他也碰巧发明了微积分，所以如果你在数学课上遇到困难，可以怪戈特弗里德。

不过，没有他就不会有计算机。在他创建这套系统后，他说：“当数字被归约为 0 和 1 时，到处都会出现美妙的秩序。”的确，计算机带来了许多美妙的事物。

这套系统也适用于更大的数字。对于 32 位数字，我们会一直计数到 4294967296 才发生溢出。当使用有符号数字时，我们会牺牲第一个或最后一个数位来存储符号，即 + 或 -。从技术上讲，这是一个带符号的 31 位数字，范围是 +2^31-1 或 -2^31，即 2147483647 到 -2147483648。尽管计算机受每个数字的位数限制，但只要我们牢记这些限制，就可以使用它。

## 8.9.3 Bitwise Or |

按位运算符 |、&、^ 和 ~ 用于在位级而非数学级别上操作数字。这些被称为“Bar”，我们假设 1 + 2 = 3。我们也可以使用 1 | 2 = 3，但这并非你想象的工作方式。或运算符 | 用于合并位。观察前面的 4 位数字，我们可以使用以下表示法：

```
1248
1001 = 9
1010 = 5
|
1011 = 13
```

在 C# 中，我们可以使用以下表示法：

```csharp
uint a = 5;    // 1 + 0 + 4 = 5
uint b = 6;    // 0 + 2 + 4 = 6
uint c = a | b; // 1 + 2 + 4 = 7
Debug.Log(c);
```

上面的示例查看 1，如果任一位是 1，则结果位设置为 1。如果两个数都是 1，则结果仍然是 1。因此，在上面的示例中，我们得到的结果是 7，而不是你可能想象的 11。

乍一看，我们可能不会立即看到按数字组成的位来使用数字的优势。然而，程序员喜欢以奇怪的方式思考，学习编写代码就是要像程序员一样思考，这从来都不是一件容易的事。

## 8.9.4 Enums and Numbers

如果使用枚举，可以将每个值设置为一个数字。

```csharp
enum CharacterClasses
{
    Farmer = 0x00,
    Fighter = 0x01,
    Thief = 0x02,
    Wizard = 0x04,
    Archer = 0x08
}
```

如果使用上面的枚举，你可以看到一些数值的赋值。你还应该注意，它们被赋予的值与二进制计数时使用的值相同。因此，如果 0000 是农民，那么 0001 是战士。这意味着 0010 是盗贼，0100 是法师，1000 是弓箭手。如果我们想要一个既是战士又是法师的多职业角色，应该怎么做？

```csharp
CharacterClasses fighter = CharacterClasses.Fighter;
ShowBits((byte)fighter);
// bits in 1:
// 10000000
```

```csharp
CharacterClasses wizard = CharacterClasses.Wizard;
ShowBits((byte)wizard);
// bits in 4:
// 00100000
```

```csharp
CharacterClasses multiClass = fighter | wizard;
ShowBits((byte)multiClass);
// bits in 5:
// 10100000
```

因此，我们可以使用语句 `multiClass = fighter | wizard;` 将两个值合并到枚举中。`multiClass` 值内部隐藏着一个 `01010000`，它是通过使用 `0001 | 0100` 合并位得到的。这可能看起来很奇怪，因为结果是 5，而 `CharacterClasses` 枚举中没有分配值为 5 的数值。不过，这是假设我们将枚举用作数字而非位，或者在这种情况下，我们将它们用作标志。我们将在下一部分详细阅读这意味着什么。

## 8.9.5 Bitwise And &

要找出哪些位正在使用，我们使用按位与运算符 &。因此，要查看位是否匹配，可以使用 & 运算符来比较两组位。

```
1248
1001 = 9
1010 = 5
&
1000 = 1
```

这显示了每个位的值，然后使用 & 运算符，我们可以看到位在操作结果中是如何被修改的。使用枚举时，我们得到以下结果。

```csharp
CharacterClasses fighter = CharacterClasses.Fighter;
ShowBits((byte)fighter);
// bits in 1:
// 10000000
```

```csharp
CharacterClasses wizard = CharacterClasses.Wizard;
ShowBits((byte)wizard);
// bits in 4:
// 00100000
```

```csharp
CharacterClasses fighterAndWizard = fighter & wizard;
ShowBits((byte)fighterAndWizard);
// bits in 0:
// 00000000
```

上述表示法仅在两个值的位都匹配 1 时才返回 1。要使用此方法检查角色的职业，可以使用以下代码片段：

```csharp
CharacterClasses multiclass = fighter | wizard;
ShowBits((byte)multiClass);
// bits in 5:
// 10100000

byte andFighter = (byte)(multiClass & CharacterClasses.Fighter);
ShowBits(andFighter);
// bits in 1:
// 10000000

byte andwizard = (byte)(multiClass & CharacterClasses.Wizard);
ShowBits(andwizard);
// bits in 4:
// 01000000
```

multiClass 在字节的第一位和第三位有 1。使用 & CharacterClasses.Fighter 可以查看 multiClass 在第一位是否有值。同样适用于检查 multiClass 在第三位是否有值。

```csharp
byte andArcher = (byte)(multiClass & CharacterClasses.Archer);
ShowBits(andArcher);
// bits in 0:
// 00000000
```

使用 & CharacterClasses.Archer 检查 multiClass 是否为弓箭手，我们看到没有匹配的位。

## 8.9.6 Bitwise Exclusive Or (^xor)

我们还可以查看哪些位不匹配。

```
1248
1001 = 9
1010 = 5
^
0011 = 12
```

以下代码片段中的 ^ 运算符显示了两组位在哪里不匹配。0 被忽略，但如果有 1，则我们会采取行动。在这种情况下，第一位和第二位不匹配。以下位是相同的，因此保持为 0。

```csharp
// ^ "Xor" also known as caret
uint a = 5; // 1 + 0 + 4 = 5
uint b = 6; // 0 + 2 + 4 = 6
uint c = a ^ b; // 1 + 2 + 0 = 3
Debug.Log(c);
// 3
```

回到我们刚才使用的枚举，我们有一个多职业的战士和法师，但如何从枚举中移除战士呢？这就是异或运算符的用途。MultiClass 是位的组合
