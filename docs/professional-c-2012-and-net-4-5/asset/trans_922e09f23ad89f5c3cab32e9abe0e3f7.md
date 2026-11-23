

picker.FileTypeFilter.Add(".png");
StorageFile file = await picker.PickSingleFileAsync();

BitmapImage image = new BitmapImage();
image.SetSource(await file.OpenReadAsync());
}
image1.Source = image;

这两个示例使用了相同的类，但方法的外观取决于所使用的编程语言。使用 .NET 时，约定是对类型、方法、属性和事件使用 PascalCase。使用 JavaScript 时，约定是对类型使用 PascalCase，对方法和属性使用 camelCase，对事件使用小写。这种语言转换由语言投影处理，它不仅更改大小写，还更改数据类型和方法名称。有关更多详细信息，请参阅后续章节。

## Windows 运行时类型

本节介绍 Windows 运行时类型，包括它们的分类以及与 .NET 类型的比较。Windows 运行时定义的类型的一个重要方面是它们与各种语言的交互。例如，将 .NET 字符串传递给 Windows 运行时方法时，不应该仅仅因为存在两种不同的技术就每次方法调用都创建一个新字符串。此处的数据传递称为封送处理（marshalling），将在第 23 章“互操作”中详细讨论。理解 Windows 运行时类型不仅在使用运行时的类和方法时很重要，而且在使用 C# 创建应由其他语言（如 C++ 和 JavaScript）使用的类型时也很重要。

让我们来看看 Windows 运行时类型的类别：

- 字符串——使用 Windows 运行时时，字符串定义为句柄 HSTRING。句柄是对字符串的引用，仅引用字符串的第一个字符。HSTRING 被添加到 .NET String 类型的缓冲区中，以寻址字符串内部的其余部分。使用 .NET 时，字符串是不可变的，无法更改。WinRT 始终假设字符串缓冲区是不可变的且以 null 结尾，这与 .NET 字符串的情况相同。.NET String 类型简单映射到 HSTRING。
- 基本数据类型——这些类型（例如 Int16、Int32、Int64、Single 和 Double）直接映射到 .NET 代表类型。WinRT DateTime 映射到 .NET DateTimeOffset。
- 数组——简单数组（例如 Int32[]）可用于基本集合。
- 枚举——这些枚举可以轻松映射到 C# enum。也可以使用标志枚举和非标志枚举。
- 结构体——WinRT 也提供结构体，但它们与 .NET 结构体类型不同。结构体只能包含基本数据类型和字符串。虽然 .NET 结构体可以实现接口，但 WinRT 不行；结构体只是一个简单的数据容器。
- 接口——这些是 Windows 运行时的核心。第 23 章讨论了 IUnknown 等 COM 接口。Windows 运行时提供的类是 COM 对象的新一代。除了 IUnknown，它们还实现 IInspectable 接口。与 IUnknown 不同，IInspectable 提供有关已实现接口和类名称的信息。
- 泛型接口——Windows 运行时也支持泛型接口。IIterable<T> 使你能够枚举集合，IVector<T> 表示元素的随机访问集合。这些接口分别映射到 IEnumerable<T> 和 IList<T>。
- 运行时类——这包括 Windows.Storage.StorageFile 等类。运行时类实现接口；例如，StorageFile 实现 IStorageFile、IStorageItem、IRandomAccessStreamReference、IInputStreamReference 和 IStorageItemProperties（除了 IUnknown 和 IInspectable 之外）。使用 .NET 应用程序时，通常只使用运行时类，而不直接使用接口。

## WINDOWS 运行时组件

虽然你已经看到 Windows 运行时与 .NET 在类型方面存在差异，但其中许多类型可以轻松映射。例如，`string` 直接映射到 `string`。如果你使用 .NET 创建 Windows 运行时组件，这些差异至关重要。Visual Studio 与应用程序模板一起提供 Windows 运行时组件模板。使用此模板，你可以创建可供其他语言（例如 C++ 和 JavaScript）使用的组件，这些组件使用 Windows 类。这与可移植类库模板不同，后者用于创建使用 .NET 变体（例如使用完整 .NET Framework、Silverlight 或带 C# 的 Windows 运行时的应用程序）的程序集。

创建 Windows 运行时组件时，提供的公共类必须是密封的。仅支持密封类型——UI 组件除外，其密封不严格。以下部分将详细介绍自动映射和有时不那么自动的映射。

### 集合

Windows 运行时定义了集合接口，这些接口会自动映射到 .NET 集合接口，如下表所示：

| WINDOWS 运行时 | .NET |
|---|---|
| Iterable<T> | IEnumerable<T> |
| Iterator<T> | IEnumerator<T> |
| IVector<T> | IList<T> |
| IVectorView<T> | IReadOnlyList<T> |
| IMap<K, V> | IDictionary<K, V> |
| IMapView<K, V> | IReadOnlyDictionary<K, V> |

创建 Windows 运行时组件时，需要返回一个接口，例如下面代码片段中所示的 `IList<string>`。无法直接返回 `List<string>`。`IList<string>` 会自动映射到 `IVector<T>`。同样，你可以将 `IList<T>` 用作方法的参数。

```csharp
public IList<string> GetStringList()
{
    return new List<string> { "one", "two" };
}
```

### 流

流与集合不同。使用 Windows 运行时流的基础当然是接口。`Windows.Storage.Streams` 命名空间还提供具体的流类，例如 `FileInputStream`、`FileOutputStream` 和 `RandomAccessStream`，以及使用流的读取器和写入器类，例如 `DataReader` 和 `DataWriter`。所有这些类都基于接口。.NET 不为流使用接口。Windows 运行时组件的公共签名始终需要流接口，例如 `InputStream`、`IOutputStream` 和 `IRandomAccessStream`。将这些接口映射到 .NET 类型（反之亦然）是通过 `WindowsRuntimeStreamExtensions` 类中定义的扩展方法完成的。如下面的代码片段所示，`AsStreamForRead` 从 `IInputStream` 创建 `Stream` 对象：

```csharp
public void StreamSample(InputStream inputStream)
{
    var reader = new StreamReader(inputStream.AsStreamForRead());
    //...
}
```

其他定义的扩展方法包括 AsStreamForWrite（用于从 IOutputStream 创建 Stream 对象）和 AsStream（用从 IRandomAccessStream 创建 Stream）。要从 .NET 流创建 Windows 运行时流，可以使用 AsInputStream 方法从 Stream 创建 IInputStream，并可以使用 AsOutputStream 方法从 Stream 创建 IOutputStream。

以下代码展示了仅使用 Windows 运行时类的一个示例。首先，创建一个 StorageFolder 对象，引用应用程序被允许写入的本地文件夹。ApplicationData.Current 返回 ApplicationData 类的当前实例，该类定义了用于读写数据的本地、漫游和临时文件夹的属性。漫游文件夹的内容会复制到用户登录的不同系统中。漫游文件夹有大小限制（配额）。编写本书时，大小限制为每个应用程序 100 KB。使用示例代码，在本地文件夹中创建一个新文件。CreateFileAsync 方法返回一个 StorageFile 对象。StorageFile 是 Windows 运行时对象，因此在调用 OpenAsync 时会返回实现 IRandomAccessStream 接口的对象。IRandomAccessStream 可以传递给 Windows 运行时 DataWriter 类的构造函数，该类用于将字符串写入文件：

```
StorageFolder folder = ApplicationData.Current.LocalFolder;
StorageFile file = await folder.CreateFileAsync("demo.txt",
    CreationCollisionOption.OpenIfExists);
IRandomAccessStream stream = await file.OpenAsync(FileAccessMode.ReadWrite);
using (var writer = new DataWriter(stream))
{
    writer.WriteString("Hello, WinRT");
    await writer.FlushAsync();
}
```

前面的示例是纯粹的 Windows 运行时代码。现在让我们看看 Windows 运行时和 .NET 的混合变体。与之前一样，创建 StorageFolder。使用 StorageFolder 时，会使用扩展方法 OpenStreamForWriteAsync。OpenStreamForWriteAsync 是由 WindowsRuntimeStorageExtensions 类定义的扩展方法，它返回 .NET Stream 对象。这使得所有使用流的 .NET 类都能写入文件，例如 StreamWriter 类。WindowsRuntimeStorageExtensions 定义在 .NET 程序集 System.Runtime.WindowsRuntime 的 System.IO 命名空间中：

```
StorageFolder folder = ApplicationData.Current.LocalFolder;
Stream stream = await folder.OpenStreamForWriteAsync("demo2.txt",
    CreationCollisionOption.ReplaceExisting);
using (var writer = new StreamWriter(stream))
{
    await writer.WriteLineAsync("Hello, .NET");
    await writer.FlushAsync();
}
```

使用流时，byte[] 也经常会用到。对于 byte[]，Windows 运行时定义了 IBuffer 接口。使用字节数组时，存在类似于流的混合搭配。使用 WindowsRuntimeBuffer 类（命名空间 System.Runtime.InteropServices.WindowsRuntime）的 Create 方法，可以从 byte[] 返回实现 IBuffer 的对象。WindowsRuntimeBufferExtensions 类提供了从 byte[] 获取 IBuffer（AsBuffer 方法）、将 byte[] 复制到 IBuffer 或反之（CopyTo）以及从 IBuffer 创建 byte[]（ToArray）的方法。

## 委托和事件

从 .NET 和 Windows 运行时来看，编程委托和事件看起来非常相似，但幕后实现不同。Windows 运行时事件只能是 Windows 运行时委托类型（或与 Windows 运行时委托类型匹配的类型）。事件不能是 EventHandler 类型，但使用 EventHandler<object> 类型是可以的。

