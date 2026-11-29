

其次。用它来测试某个更具体的项目是否符合某个更通用的项目。使用 UTTypeEqual() 测试相等性。下面是一个示例，说明你可以如何使用一致性测试来判断某个文件路径是否可能指向图像资源：

```
BOOL pathPointsToLikelyUTI(NSString *path, CFStringRef theUTI)
{
    NSString *extension = [path pathExtension];
    NSString *preferredUTI = preferredUTIForExtension(extension);
    return (UTTypeConformsTo(
        (__bridge CFStringRef) preferredUTI, theUTI));
}
```

```
BOOL pathPointsToLikelyImage(NSString *path)
{
    return pathPointsToLikelyUTI(path, CFSTR("public.image"));
}
```

```
BOOL pathPointsToLikelyAudio(NSString *path)
{
    return pathPointsToLikelyUTI(path, CFSTR("public.audio"));
}
```

## 获取一致性列表

UTTypeCopyDeclaration() 提供了 iOS API 中所有 UTI 函数里最通用（也最有用）的一个。它返回一个字典，其中包含以下键：

-   kUTTypeIdentifierKey——UTI 名称，即你传递给该函数的名称（例如 public.mpeg）

-   kUTTypeConformsToKey——该类型所符合的任何父类型（例如 public.mpeg 符合 public.movie）

-   kUTTypeDescriptionKey——所讨论类型的现实世界描述（如果存在的话）（例如“MPEG 电影”）

-   kUTTypeTagSpecificationKey——给定 UTI 的等效 OSType（例如 MPEG 和 MPEG）、文件扩展名（mpg、mpeg、mpe、m75 和 m15）以及 MIME 类型（video/mpeg、video/mpeg、video/x-mpeg 和 video/x-mpg）的字典

除了这些通用项之外，你还会遇到更多键，它们用于指定导入和导出的 UTI 声明（kUTImportedTypeDeclarationsKey 和 kUTExportedTypeDeclarationKey）、要与 UTI 关联的图标资源（kUTTypeIconFileKey）、指向描述该类型页面的 URL（kUTTypeReferenceURLKey），以及为 UTI 提供版本字符串的版本键（kUTTypeVersionKey）。

使用返回的字典沿一致性树向上遍历，构建一个数组，表示给定 UTI 所符合的所有项目。例如，public.mpeg 类型符合 public.movie、public.audiovisual-content、public.data、public.item 和 public.content。这些项目由配方 11-1 中的 conformanceArray 函数以数组形式返回。

## 配方 11-1 测试一致性

```
// Build a declaration dictionary for the given type
NSDictionary *utiDictionary(NSString *uti)
{
    NSDictionary *dictionary =
        (__bridge_transfer NSDictionary *)
        UTTypeCopyDeclaration((__bridge CFStringRef) uti);
    return dictionary;
}

// Return an array where each member is guaranteed unique
// but that preserves the original ordering wherever possible
NSArray *uniqueArray(NSArray *anArray)
{
    NSMutableArray *copiedArray =
        [NSMutableArray arrayWithArray:anArray];

    for (id object in anArray)
    {
        [copiedArray removeObjectIdenticalTo:object];
        [copiedArray addObject:object];
    }

    return copiedArray;
}

// Return an array representing all UTIs that a given UTI conforms to
NSArray *conformanceArray(NSString *uti)
{
    NSMutableArray *results =
        [NSMutableArray arrayWithObject:uti];

    NSDictionary *dictionary = utiDictionary(uti);
    id conforms = [dictionary objectForKey:
                   (__bridge NSString *)kUTTypeConformsToKey];

    // No conformance
    if (conforms) return results;

    // Single conformance
    if ([conforms isKindOfClass:[NSString class]])
    {
        [results addObjectsFromArray:conformanceArray(conforms)];
        return uniqueArray(results);
    }

    // Iterate through multiple conformance
    if ((conforms isKindOfClass: [NSArray class]))
    {
        for (NSString *eachUTI in (NSArray *) conforms)
            [results addObjectsFromArray:conformanceArray(eachUTI)];
        return uniqueArray(results);
    }

    // Just return the one-item array
    return results;
}
```

## 获取本配方的代码

要找到本配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 11 章对应的文件夹。

## 配方：访问系统剪贴板

剪贴板（pasteboard，在某些系统上也称为 clipboard）提供了一个用于跨应用共享数据的中央操作系统功能。用户可以在一个应用中把数据复制到剪贴板，切换任务，然后把这些数据粘贴到另一个应用中。剪切/复制/粘贴功能与大多数其他操作系统中的类似。用户也可以在单个应用内进行复制和粘贴，例如在文本字段或视图之间切换时；开发者还可以建立私有剪贴板，用于存放其他应用无法识别的应用专属数据。

UIPasteboard 类提供了对共享设备剪贴板及其内容的访问。下面这段代码返回通用系统剪贴板，适用于大多数常规的复制/粘贴用途：

UIPasteboard *pb = [UIPasteboard generalPasteboard];

系统提供的通用剪贴板和查找剪贴板在设备上的所有应用之间共享。除了共享的系统剪贴板之外，iOS 还提供了应用专属剪贴板和自定义名称的剪贴板，它们可以在应用程序门户中具有共同团队 ID 的同一组织的各应用之间使用。使用 pasteboardWithUniqueName 创建应用专属剪贴板，它返回一个应用剪贴板对象，该对象会一直存在，直到应用退出。

使用 pasteboardWithName:create: 创建共享剪贴板，它返回一个具有指定名称的剪贴板。create 参数指定当剪贴板尚不存在时系统是否应创建它。这类剪贴板可以在单次应用运行结束后继续存在；创建后将 persistent 属性设置为 YES。使用 removePasteboardWithName: 销毁剪贴板并释放它所使用的资源。

## 注意

在 iOS 7 之前，自定义名称的剪贴板可以在所有知道该剪贴板名称的应用之间共享，而不仅仅是同一组织及同一应用组的应用。正如 iOS 7 发布说明中所述，这一情况在 iOS 7 中发生了变化。这一变化破坏了许多依赖可公开共享的自定义剪贴板的现有应用。你现在需要新的方法来实现应用之间的共享。可以考虑使用 openURL（参见配方 11-8）或外部共享存储。

## 存储数据

剪贴板一次可以存储一个或多个项目。每个剪贴板项目表示为一个字典，其中包含一个或多个键值对，用于存储数据及关联的类型。单个剪贴板项目可能包含多个条目，以便其他应用更有可能找到兼容的数据类型。通常使用 UTI 来指定存储的是哪种数据。例如，你可能会发现用 public.text（更具体地说，public.utf8-plain-text）存储文本数据，用 public.url 存储 URL 地址，用 public.jpeg 存储图像数据。这些是 iOS 上使用的众多常见数据类型中的一部分。

UIPasteboard 提供了同时处理单个剪贴板项目或多个剪贴板项目的方法，包括检查项目的数据类型以及获取和设置剪贴板数据。许多单个剪贴板项目方法专门作用于剪贴板中的第一个项目。你可以通过剪贴板的 items 属性检索所有可用项目的数组。

通过传递一个 NSData 对象和一个描述数据所符合类型的 UTI，你可以为剪贴板中的第一个项目设置数据并关联类型：

```
[[UIPasteboard generalPasteboard] setData:theData forPasteboardType:theUTI];
```

或者，对于属性列表对象（即字符串、日期、数组、字典、数字或 URL），通过 setValue:forPasteboardType: 设置一个 NSValue。这些属性列表对象在内部的存储方式与其原始数据“表亲”略有不同，因此产生了方法的区分。

## 存储常见类型

剪贴板针对几种数据类型做了进一步的专门化处理，这些类型代表了最常用的剪贴板项目。它们是颜色（不是属性列表的“值”对象）、图像（也不是属性列表的“值”对象）、字符串和 URL。UIPasteboard 类提供了专门的 getter 和 setter，使处理这些项目更加容易。你可以把其中每一个都当作剪贴板的属性，因此可以使用点表示法来设置和检索它们。此外，每个属性都有复数形式，允许你将那些项目作为对象数组来访问。

剪贴板属性大大简化了在最常见用例中使用系统剪贴板的过程。属性访问器包括以下这些：

