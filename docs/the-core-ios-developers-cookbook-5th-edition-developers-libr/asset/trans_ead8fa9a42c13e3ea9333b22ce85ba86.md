
## UIImagePickerControllerSourceTypeCamera

此源类型使用户能够使用 iPhone 内置摄像头拍摄照片。该源类型支持选择前置和后置摄像头，并支持拍摄静态照片和视频。

尽管您可能希望对 iCloud 以及共享照片流和个人照片流进行更精细的访问，但目前您可以访问整个图库、仅相机胶卷或仅相机。请将您的增强建议提交至 http://bugreport.apple.com。

# 在 iPhone 和 iPad 上呈现选择器

图 8-1 展示了在 iPhone 和 iPad 上使用图库源呈现的图像选择器。`UIImagePickerController` 类设计为在类 iPhone 设备（左）上以模态方式呈现，或在平板（右）上以弹出框方式呈现。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_345_0.png)

图 8-1 核心图像选择器允许用户从媒体库中存储的照片中选择图像。

在类 iPhone 设备上，以模态方式呈现选择器。在 iPad 上，改为将选择器嵌入弹出框中。切勿将图像选择器推入现有导航栈。在旧版 iOS 上，这样做会在主导航栏下方创建第二个导航栏。在现代版 iOS 上，它会抛出一个讨厌的异常：“Pushing a navigation controller is not supported by the image picker”。

# 示例：选择图像

在最简单的用途中，图像选择器使用户能够浏览其图库并选择已存储的照片。示例 8-1 演示了如何创建和呈现选择器，以及检索用户选择的图像。在继续了解一般操作方法之前，您需要了解两个关键操作方法。

# 操作指南：向模拟器添加照片

在 Mac 上运行此示例之前，您可能希望填充模拟器的照片收藏。您可以通过两种方式执行此操作。首先，您可以从 Finder 将图像拖放到模拟器上。每张图像都会在 Mobile Safari 中打开，然后您可以长按并选择“存储图像”，将图像复制到您的照片图库中。

按您喜欢的方式设置好测试照片收藏后，导航到 Mac 主目录资源库中的 Application Support 文件夹。打开 iPhone Simulator 文件夹，然后打开您当前使用的 iOS 版本对应的文件夹（例如 7.0）。在其中，您会找到一个 Media 文件夹。Media 文件夹的路径如下所示：`/Users/(Your Account)/Library/Application Support/iPhone Simulator/(OS Version)/Media`。

将新填充的 Media 文件夹备份到方便的位置。创建备份可让您将来无需逐张重新添加照片即可恢复它。每次重置模拟器的内容与设置时，这些素材都会被删除。手头有一个可直接拖入并用于测试的文件夹，可以节省大量时间。

或者，购买一份 Ecamm 的 PhoneView（http://ecamm.com）。PhoneView 通过 Apple 文件连接（AFC）服务提供对设备 Media 文件夹的访问。连接 iPhone 或 iPad，启动该应用程序，然后将文件夹从 PhoneView 拖放到您的 Mac 上。确保在 PhoneView 偏好设置中勾选“显示整个磁盘”，以查看所有相关文件夹。

使用 PhoneView，将设备上的 DCIM、PhotoData 和 Photos 文件夹复制到您 Mac 上的某个文件夹。复制完成后，退出模拟器，并将复制的文件夹添加到 `~/Library/Application Support/iPhone Simulator/(OS Version)/Media` 目标位置。下次启动模拟器时，您的新媒体将在“照片”应用中等待您。

# 资源库模块

此示例使用资源库模块。请务必使用 `@import AssetsLibrary;` 将其添加到您的源文件中。

使用资源库听起来可能很复杂，但这样做是处理图像选择器的最佳实践，背后有充分的根本原因。图像选择器可能返回一个资源 URL，而不提供可直接使用的图像。示例 8-1 假定存在这种可能性，并提供了一种从资源库加载图像的方法（`loadImageFromAssetURL:into:`）。一个典型的 URL 如下所示：
`assets-library://asset/JPG701d-553F6592-43C9-45A0-BB51-28A726727436&ext=JPG`

此 URL 提供对媒体的直接访问。

幸运的是，Apple 现已解决一个极其恼人的资源库问题。过去，iOS 会请求用户许可使用其位置——用户经常会拒绝此类许可。应用会卡住，因为您无法强制系统再次询问。从 iOS 6 开始，提示信息会正确说明应用希望访问用户的照片而非位置，有望促使用户授予访问权限。通过查询该类的 `authorizationStatus` 来确定您的授权状态。您可以通过打开“设置”>“隐私”，并逐个应用更新基于服务的权限（如位置和照片访问），来重置这些已授予的权限。

不幸的是，自 iOS 7 初始版本起，Apple 在 iPad 上添加了一个与资源库授权相关的严重错误。如果您在弹出框中显示选择器，从权限请求返回时会发生崩溃。重启应用可解决该问题，但会提供糟糕的首次运行体验。一种变通方法是在显示弹出框之前请求资源库访问权限：

```objc
// Force authorization for asset library
[assetsLibrary enumerateGroupsWithTypes:ALAssetsGroupAll
    usingBlock:^(ALAssetsGroup *group, BOOL *stop) {
        // If authorized, catch the final iteration and display popover
        if (group == nil) {
            dispatch_async(dispatch_get_main_queue(), ^{
                popover = [[UIPopoverController alloc]
                    initWithContentViewController:
                    viewControllerToPresent];
                popover.delegate = self;
                [popover presentPopoverFromBarButtonItem:
                    self.navigationItem.rightBarButtonItem
                    permittedArrowDirections:
                    UIPopoverArrowDirectionAny
                    animated:YES];
            });
        }
        *stop = YES;
    } failureBlock:nil];
```

在解决了这些过程细节之后，下一节将介绍图像选择器本身。

# 呈现选择器

通过分配并初始化来创建图像选择器。接下来，将其源类型设置为图库（所有图像）或相机胶卷（拍摄的图像）。示例 8-1 设置照片图库源类型，允许用户浏览所有图库图像。

```objc
UIImagePickerController *picker = [[UIImagePickerController alloc] init];
picker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary;
```

一个可选的编辑属性（`allowsEditing`）为交互式选择过程增加了一个步骤。启用后，它允许用户在完成选择之前缩放和构图所选图像。禁用时，任何媒体选择都会立即将控制权重定向到选择器生命周期的下一阶段。

请务必设置选择器的委托属性。委托属性遵循 `UINavigationControllerDelegate` 和 `UIImagePickerControllerDelegate` 协议；它在用户选择图像或取消选择后接收回调。将图像选择器控制器与弹出框一起使用时，还要声明 `UIPopoverControllerDelegate` 协议。

在类 iPhone 设备上工作时，始终以模态方式呈现选择器；在运行时检查活动设备。以下测试（iOS 3.2 及更高版本）在 iPhone 上运行时返回 true，在 iPad 上运行时返回 false：

```objc
#define IS_IPHONE (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPhone)
```

以下代码片段展示了图像选择器的典型呈现模式：

```objc
if (IS_IPHONE) {
    [self presentViewController:picker animated:YES completion:nil];
} else {
    if (popover) [popover dismissPopoverAnimated:NO];
    popover = [[UIPopoverController alloc]
               initWithContentViewController:picker];
    popover.delegate = self;
    [popover presentPopoverFromBarButtonItem:
     self.navigationItem.rightBarButtonItem
     permittedArrowDirections:UIPopoverArrowDirectionAny
     animated:YES];
}
```

# 处理委托回调

示例 8-1 考虑了以下三种可能的图像选择器回调场景：

- 用户已成功选择图像。
- 用户已点按“取消”（仅在模态呈现中可用）。
- 用户通过点按外部区域关闭了嵌入选择器的弹出框。

后两种情况很简单。对于模态呈现，关闭控制器。对于弹出框，移除任何持有该实例的本地引用。处理选择则需要更多工作。
