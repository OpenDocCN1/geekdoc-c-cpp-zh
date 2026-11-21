

}
if ([isDirectory boolValue]) {
    [mutableFileURLs addObject:fileURL];
}
}

## 创建目录

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSString *documentsPath =
    [NSSearchPathForDirectoriesInDomains(
        NSDocumentDirectory, NSUserDomainMask, YES)
    firstObject];
NSString *imagesPath = [documentsPath
    stringByAppendingPathComponent:@"images"];
if (![fileManager fileExistsAtPath:imagesPath]) {
    [fileManager createDirectoryAtPath:imagesPath
              withIntermediateDirectories:NO
                           attributes:nil
                            error:nil];
}
```

## 删除文件

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSString *documentsPath =
    [NSSearchPathForDirectoriesInDomains(
        NSDocumentDirectory, NSUserDomainMask, YES)
    firstObject];
NSString *filePath = [documentsPath stringByAppendingPathComponent:@"image.png"];
NSError *error = nil;
if (![fileManager removeItemAtPath:filePath
                           error:&error]) {
    NSLog(@"[Error] %@ (%@)", error, filePath);
}
```

## 确定文件的创建日期

```
NSFileManager *fileManager =
    [NSFileManager defaultManager];
NSString *documentsPath =
    [NSSearchPathForDirectoriesInDomains(
        NSDocumentDirectory, NSUserDomainMask, YES)
    firstObject];
NSString *filePath = [documentsPath stringByAppendingPathComponent:@"Document.pages"];
NSDate *creationDate;
if ([fileManager fileExistsAtPath:filePath]) {
    NSDictionary *attributes =
        [fileManager attributesOfItemAtPath:filePath
                                   error:nil];
    creationDate = attributes[NSFileCreationDate];
}
```

## NSFileManagerDelegate

- fileManager:shouldMoveItemAtURL:toURL:
- fileManager:shouldCopyItemAtURL:toURL:
- -fileManager:shouldRemoveItemAtURL:
- -fileManager:shouldLinkItemAtURL:toURL:

## NSValue

NSValue 是单个 C 或 Objective-C 数据值的容器。它可以保存标量和值类型，以及指针和对象 ID。

## valueWithBytes:objCType:

- value: 新 NSValue 对象的值。
- type: value 的 Objective-C 类型。type 应该使用 Objective-C @encode() 编译器指令创建；不应将其硬编码为 C 字符串。

## valueWithNonretainedObject:

简而言之，valueWithNonretainedObject: 允许将对象添加到集合中，而无需满足保留要求。

## NSDataDetector

NSDataDetector 是 NSRegularExpression 的子类，但它不是匹配 ICU 模式，而是检测半结构化信息：日期、地址、链接、电话号码和交通信息。

```
NSError *error = nil;
NSDataDetector *detector =
    [NSDataDetector dataDetectorWithTypes:NSTextCheckingTypeAddress | NSTextCheckingTypePhoneNumber error:&error];
NSString *string = @"123 Main St. / (555) 555-5555";
[detector enumerateMatchesInString:string
                           options:NSMatchingOptions(
                           range:NSMakeRange(0, [string length])
                        usingBlock:^(NSTextCheckingResult *result,
                                     NSMatchingFlags flags,
                                     BOOL *stop)
{
    if (result.resultType == NSTextCheckingTypePhoneNumber)
    {
        NSLog(@"Match: %@", result.phoneNumber);
    }
}])];
```

初始化 NSDataDetector 时，请务必仅指定感兴趣的类型。每增加一种要检查的类型，都会带来不可忽略的性能开销。

## NSCache

## NSHashTable & NSMapTable

## UIAppearance

UIAppearance 允许在整个应用程序中一致地自定义视图和控件的外观。

为了使其在现有的 UIKit 结构中工作，Apple 设计了一个相当巧妙的解决方案：UIAppearance 是一个协议，它返回一个代理，该代理将任何配置转发给特定类的每个实例。

*为什么使用代理而不是直接在 UIView 上定义属性或方法？因为存在非 UIView 对象，例如 UIBarButtonItem，它们会渲染自己的组合视图。*

### +appearance

要自定义类所有实例的外观，请使用 appearance 获取该类的外观代理。例如，要修改所有 UINavigationBar 实例的着色颜色：

```
[[UINavigationBar appearance] setTintColor:myColor];
```

### +appearanceWhenContainedIn:

要以适应包含在容器类实例中或层级中实例的方式自定义外观，请使用 appearanceWhenContainedIn: 获取该类的外观代理：

```
[[UIBarButtonItem appearanceWhenContainedIn:[UINavigationBar class], nil] setTintColor:myNavBarColor];
[[UIBarButtonItem appearanceWhenContainedIn:[UINavigationBar class], nil] setTintColor:myPopoverNavBarColor];
[[UIBarButtonItem appearanceWhenContainedIn:[UIToolbar class], nil] setTintColor:myToolbarColor];
[[UIBarButtonItem appearanceWhenContainedIn:[UIToolbar class], [UIPopoverController class], nil] setTintColor:myPopover
```

### 在自定义 UIView 子类中实现

TODO

### 确定哪些属性适用于 UIAppearance

要了解哪些方法适用于 UIAppearance，不得不在头文件中进行 grep 搜索：

```
$ cd /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS*.sdk/System/Library/
$ grep -H UI_APPEARANCE_SELECTOR ./* | sed 's/ _OSX_AVAILABLE_STARTING(__MAC_NA, __IPHONE_5_0) UI_APPEARANCE_SELECTOR;/;
```

## NSLocalizedString

