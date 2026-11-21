

## 如何处理二进制文件

要读取和写入二进制文件中的数据，你使用 BinaryReader 和 BinaryWriter 类。你将在后续的图中学习如何使用这些类，并看到一个可用于读取和写入二进制文件的类。

## 如何写入二进制文件

图 21-8 展示了如何使用 BinaryWriter 类将数据写入二进制文件。首先，你使用本图顶部的语法创建一个 BinaryWriter 对象。为此，你必须将一个 FileStream 对象作为 BinaryWriter 类构造函数的参数提供。这将流与 BinaryWriter 对象关联，以便可用于写入文件。

创建 BinaryWriter 对象后，你可以使用其 Write 方法写入所有类型的数据。该方法首先确定传递给它的数据类型。然后，它将该类型的数据写入文件。例如，如果你将包含十进制值的变量传递给 Write 方法，该方法不会将十进制值转换为字符串。相反，它将直接将十进制值写入文件。

示例展示了此过程的工作原理。这里，为指定具有仅写访问权限的文件的文件流创建了一个二进制写入器。由于 mode 参数已设置为 Create，如果文件存在则会覆盖该文件，如果文件不存在则会创建该文件。然后，使用 foreach 循环将名为 products 的 List<> 集合中的元素写入文件。由于 List<> 集合中的每个元素都是 Product 类的对象，因此 Product 对象的每个属性都使用 Write 方法分别写入文件。在 List<> 集合中的所有元素都写入文件后，使用 Close 方法关闭 BinaryWriter 和 FileStream 对象。

### 创建 BinaryWriter 对象的基本语法

```
new BinaryWriter(stream)
```

### BinaryWriter 类的常用方法

| 方法 | 说明 |
| :--- | :--- |
| Write(data) | 将指定数据写入输出流。 |
| Close() | 关闭 BinaryWriter 对象及其关联的 FileStream 对象。 |

### 将 Product 对象集合中的数据写入二进制文件的代码

```
BinaryWriter binaryOut =
new BinaryWriter(
new FileStream(path, FileMode.Create, FileAccess.Write));

foreach (Product product in products)
{
    binaryOut.Write(product.Code);
    binaryOut.Write(product.Description);
    binaryOut.Write(product.Price);
}

binaryOut.Close();
```

### 说明

- 你使用 BinaryWriter 对象将数据写入二进制文件。在大多数情况下，你将按规定的顺序一次写入一个字段。
- 与提供多个方法用于读取包含不同类型数据的字段的 BinaryReader 类不同，BinaryWriter 类提供一个单一的 Write 方法用于将数据写入文件。该方法根据参数的数据类型确定正在写入的数据类型。

## 如何读取二进制文件

图 21-9 展示了如何使用 BinaryReader 类从二进制文件读取数据。与 BinaryWriter 类类似，你传递给 BinaryReader 的参数是将流连接到文件的 FileStream 对象的名称。

在二进制文件中，没有终止字符来指示一条记录在哪里结束、另一条记录在哪里开始。因此，你不能一次读取整条记录。相反，你必须一次读取一个字符或一个字段。为此，你使用本图中显示的 BinaryReader 类的 Read 方法。这样做时，你必须使用要读取的字段的数据类型的相应方法。例如，要读取布尔字段，你使用 ReadBoolean 方法。要读取十进制字段，你使用 ReadDecimal 方法。

BinaryReader 类提供用于读取 .NET Framework 提供的大多数数据类型的方法。但是，本图仅显示其中最常用的方法。有关方法的完整列表，请参阅 BinaryReader 类的在线帮助信息。

在读取下一个字符或字段之前，你要确保自己没有到达文件末尾。为此，你使用 PeekChar 方法。然后，如果还有至少一个字符可读，该方法将返回该字符而不将光标移动到文件中的下一个位置。如果没有其他字符，PeekChar 方法返回 -1。然后，你可以使用 Close 方法关闭二进制读取器及其关联的文件流。

示例展示了如何使用其中一些方法。这里，为将具有只读访问权限的文件创建了一个 FileStream 对象。由于文件流的 mode 参数指定 OpenOrCreate，如果存在现有文件则打开它，或者创建一个新的空文件并打开它。然后，为该文件流创建一个新的 BinaryReader 对象。最后，执行以下 while 循环，直到 PeekChar 方法返回 -1，这意味着已到达文件末尾。

在 while 循环中，每条记录中的三个字段被读取并分配给 Product 对象的属性。由于每条记录中的前两个字段包含字符串数据，因此使用 ReadString 方法检索它们的内容。由于第三个字段包含十进制数据，因此使用 ReadDecimal 方法检索其内容。然后，Product 对象被添加到 List<> 集合中。当 while 循环结束时，BinaryReader 对象的 Close 方法用于关闭 BinaryReader 和 FileStream 对象。

### 创建 BinaryReader 对象的基本语法

```
new BinaryReader(stream)
```

### BinaryReader 类的常用方法

| 方法 | 说明 |
|---|---|
| PeekChar() | 返回输入流中的下一个可用字符，而不移动到下一个位置。如果没有更多字符可用，此方法返回 -1。 |
| Read() | 返回输入流中的下一个可用字符，并移动到文件中的下一个位置。 |
| ReadBoolean() | 从输入流返回一个布尔值，并将流的当前位置前移一个字节。 |
| ReadByte() | 从输入流返回一个字节，并相应地移动流的当前位置。 |
| ReadChar() | 从输入流读取一个字符，并相应地移动流的当前位置。 |
| ReadDecimal() | 从输入流读取一个十进制值，并将流的当前位置前移 16 个字节。 |
| ReadInt32() | 从输入流返回一个 4 字节有符号整数，并将流的当前位置前移 4 个字节。 |
| ReadString() | 从输入流返回一个字符串，并按字符串中的字符数移动流的当前位置。 |
| Close() | 关闭 BinaryReader 对象及其关联的 FileStream 对象。 |

### 从二进制文件读取数据到 Product 对象集合的代码

```
BinaryReader binaryIn =
    new BinaryReader(
        new FileStream(path, FileMode.OpenOrCreate, FileAccess.Read));
List<Product> products = new List<Product>();
while (binaryIn.PeekChar() != -1)
{
    Product product = new Product();
    product.Code = binaryIn.ReadString();
    product.Description = binaryIn.ReadString();
    product.Price = binaryIn.ReadDecimal();
    products.Add(product);
}
binaryIn.Close();
```

### 说明

- 你使用 BinaryReader 对象从二进制文件读取单个字符或整个字段。要读取单个字符，你使用 Read 方法。要读取字段，你使用指示字段包含的数据类型的方法。
- 你可以使用 PeekChar 方法来确定输入流是否位于流的末尾。

## 处理二进制文件的类

图 21-10 展示了你在图 21-7 中看到的 ProductDB 类的代码，但这次它使用二进制文件而不是文本文件。由于此类中的方法与文本文件的方法相似，你不应该在理解其工作原理时遇到任何困难。
但是请注意，此类中两个方法的签名与图 21-7 中 ProductDB 类的方法签名相同。因此，这两个类都可以与第 12 章中介绍的产品维护应用程序一起使用。这清楚地说明了封装的好处：调用方法不知道也不关心方法是如何实现的。因此，程序员可以更改这些方法的实现方式，而无需更改应用程序的其余部分。

