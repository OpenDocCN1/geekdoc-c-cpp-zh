
- 基于变换的更新有助于让你的集合视图布局栩栩如生。不要害怕让你的界面通过动画来响应用户交互。同时，避免为了加特效而加特效。恰到好处的动画往往能起到事半功倍的效果。

- 说到动画，本章用于处理项的 `inserted` 和 `deleted` 属性方法同样适用于补充元素。这一特性允许你为你的集合中新章节的到达和消失添加动画效果。

- 类似的，要有意义地整合手势。如果用户不太可能发现你的长按或三击添加/删除请求，那就跳过它。相反，使用弹出框、菜单、悬浮层或简单的按钮来传达如何管理和更改项目。

- 在探索布局时，不要依赖流式布局文档。相反，请浏览 `UICollectionViewLayout` 抽象父类。它详细列出了你需要重写的核心方法。

- 最后，务必在设备上测试。布局的性能，特别是那些频繁更新或使用变换的布局，无法在模拟器上准确呈现。设备测试加上 Instruments 工具，能更好地反映你实际上是否对展示层提出了过高的要求。

## 文档与数据共享

在 iOS 下，应用程序可以使用各种系统功能共享信息和数据，以及将一个应用程序的控制权转移到另一个应用程序。每个应用程序都可以访问通用的系统剪贴板，从而实现跨应用程序的复制和粘贴。应用程序可以请求若干由系统提供的“操作”应用于文档，例如打印、发推文或发布到 Facebook。应用程序可以声明自定义 URL 方案，这些方案可以嵌入在文本和网页中。本章介绍了在应用程序之间集成文档和数据共享的方式。你将看到如何将这些功能添加到你的应用程序中，并明智地使用它们，使你的应用成为 iOS 生态系统中的合作公民。

### 食谱：处理统一类型标识符

统一类型标识符 (UTIs) 代表了 iOS 信息共享的核心组件。你可以将它们视为下一代 MIME 类型。UTIs 是标识资源类型（如图像和文本）的字符串。UTIs 指定了用于通用数据对象的信息类型。它们在实现这一点时不依赖于旧的指标，例如文件扩展名、MIME 类型或文件类型元数据（如 OSTypes）。UTIs 用一种更新、更灵活的技术取代了这些项目。

UTIs 使用反向域名式的命名约定。常见的 Apple 衍生标识符如下所示：public.html 和 public.jpeg。它们分别指的是 HTML 源文本和 JPEG 图像，两者都是专业化的信息类型。

继承在 UTIs 中起着重要作用。UTIs 使用一种类似面向对象的继承系统，其中子 UTI 与父级具有“是一种”（is-a）关系。子 UTI 继承父级的所有属性，但增加了关于其所代表数据类型的进一步特异性。这是因为每个 UTI 可以根据需要扮演更通用或更具体的角色。以 JPEG UTI 为例。JPEG 图像 (public.jpeg) 是一种图像 (public.image)，进而是一种数据 (public.data)，进而是一种用户可查看（或可听）的内容 (public.content)，进而是一种项目 (public.item)，这是 UTIs 的通用基础类型。这个层次结构称为一致性（conformance），其中子 UTI 符合父 UTI。例如，更具体的 jpeg UTI 符合更通用的 image 或 data UTI。

图 11-1 Apple 的公共 UTI 一致性树。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_473_0.png)

UTIs 支持多重继承。一个项可以符合多个 UTI 父类。因此，你可以想象一种数据类型，它提供文本和图像容器，并声明符合这两者。

没有中央注册中心用于 UTI 项，尽管每个 UTI 都应遵循约定。公共领域保留用于 iOS 特有的类型，这些类型对大多数应用程序是通用的。Apple 已生成一个完整的公共项家族层次结构。使用标准的反向域名命名（例如，com.sadun.myCustomType 和 com.apple.quicktime-movie）添加任何第三方公司特定名称。

### 从文件扩展名确定 UTIs

Mobile Core Services 模块提供了允许你根据文件扩展名检索 UTI 信息的实用工具。使用这些基于 C 的函数时，请务必导入该模块。以下函数在传入路径扩展名字符串时返回首选 UTI。首选标识符是单个 UTI 字符串：

```
#import <MobileCoreServices.h>

NSString *preferredUTIForExtension(NSString *ext)
{
    // Request the UTI for the file extension
    NSString *theUTI = (__bridge_transfer NSString *)
    UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassFilenameExtension,
        (__bridge CFStringRef) ext, NULL);
    return theUTI;
}
```

你可以使用 `kUTTagClassMIMETYPE` 作为第一个参数，将 MIME 类型而不是文件扩展名传递给 `UTTypeCreatePreferredIdentifierForTag()`。此函数为给定的 MIME 类型返回首选 UTI：

```
NSString *preferredUTIForMIMEType(NSString *mime)
{
    // Request the UTI for the MIME type
    NSString *theUTI = (__bridge_transfer NSString *)
    UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassMIMEType,
        (__bridge CFStringRef) mime, NULL);
    return theUTI;
}
```

这些函数合在一起，允许你从文件扩展名和 MIME 类型转换到用于现代文件访问的 UTI 类型。

### 从 UTI 转换为扩展名或 MIME 类型

要反向操作，即从 UTI 生成首选扩展名或 MIME 类型，请使用 `UTTypeCopyPreferredTagWithClass()`。当传入 `public.jpeg` 时，以下函数分别返回 `jpeg` 和 `image/jpeg`：

```
NSString *extensionForUTI(NSString *aUTI)
{
    CFStringRef theUTI = (__bridge CFStringRef) aUTI;
    CFStringRef results =
    UTTypeCopyPreferredTagWithClass(
        theUTI, kUTTagClassFilenameExtension);
    return (__bridge_transfer NSString *)results;
}
```

```
NSString *mimeTypeForUTI(NSString *aUTI)
{
    CFStringRef theUTI = (__bridge CFStringRef) aUTI;
    CFStringRef results =
    UTTypeCopyPreferredTagWithClass(
        theUTI, kUTTagClassMIMETYPE);
    return (__bridge_transfer NSString *)results;
}
```

你必须在这些函数的叶级层操作——即在直接声明类型扩展名的层级。你不能引用父类型。扩展名在属性列表 (property lists) 中声明，在那里描述了诸如文件扩展名和默认图标等特性。因此，例如，将 `public.text` 或 `public.movie` 传递给扩展名函数会返回 `nil`，而 `public.plain-text` 和 `public.mpeg` 分别返回扩展名 `txt` 和 `mpg`。

前几项位于一致性树中太高的位置，提供的是抽象类型而不是具体实现。目前没有一个 API 函数可以向下查找，以找到当前为应用程序定义的从给定类派生的项。你可能想要在 bugreport.apple.com 提交一个增强请求。当然，所有扩展名和 MIME 类型都注册在某个地方（否则，`UTTypeCopyPreferredTagWithClass()` 查找是如何工作的？），因此将扩展名映射到更通用的 UTIs 的能力应该是可能的。

### MIME 辅助

虽然扩展名到 UTI 的服务是详尽的，可以为几乎所有你扔给它的扩展名返回 UTI，但 UTI 到 MIME 的结果却是零星不全的。对于任何常见项，你通常都能生成正确的 MIME 表示；较少见的项目则很少见。

以下行显示了一系列扩展名、它们的 UTIs（通过 `preferredUTIForExtension()` 获取）以及从每个 UTI 生成的 MIME 类型（通过 `mimeTypeForUTI()`）：

```
xiv: dyn.ag68u5d0 / (null)
xlw: com.microsoft.excel.xlw / application/vnd.ms-excel
xlm: dyn.age8iu5k / (null)
xml: public.xml / application/xml
z: public.z-archive / application/x-z-compress
zip: public.zip-archive / application/zip
zoo: dyn.age8i95k / (null)
zsh: public.zsh-script / (null)
```

正如你所见，有很多空白。这些函数在无法找到匹配项时返回 `nil`。为了解决这个问题，本食谱的示例代码包含了一个额外的 MIMEHelper 类。它定义了一个函数，返回为提供的扩展名生成的 MIME 类型：

```
NSString *mimeForExtension(NSString *extension);
```

其扩展名和 MIME 类型源自 Apache 软件基金会，该基金会已将其列表置于公共领域。在本食谱示例代码中的 450 个扩展名中，iOS 返回了所有 450 个 UTI，但仅返回了 89 个 MIME 类型。Apache 列表将这个数量增加到了 230 个可识别的 MIME 类型。

### 测试一致性

你可以使用 `UTTypeConformsTo()` 函数来测试一致性。此函数接受两个参数：源 UTI 和用于比较的 UTI。如果第一个 UTI 符合

