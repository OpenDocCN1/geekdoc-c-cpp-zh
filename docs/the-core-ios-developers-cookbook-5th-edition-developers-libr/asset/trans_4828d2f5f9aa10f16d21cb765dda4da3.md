

选择器通过将自定义信息字典返回给其指定的委托来结束自身的生命周期。该信息字典包含与用户选择相关的键/值对。根据图像选择器的设置方式以及用户选择的媒体种类，该字典可能只包含其中少数几个键，也可能包含很多个键。

例如，当处理通过 Safari 拖入模拟器的图像时，预计只会看到媒体类型和引用 URL。而在设备上拍摄并通过选择器编辑过的图像，则可能包含此处列出的全部六个键：

-   **UIImagePickerControllerMediaType**——定义用户选择的媒体种类——通常是图像的 public.image 或影片的 public.movie。媒体类型定义在 Mobile Core Services 框架中。在此上下文中，媒体类型主要用于向系统剪贴板添加项目。

-   **UIImagePickerControllerCropRect**——以存储 CGRect 的 NSValue 形式返回用户所选的图像部分。

-   **UIImagePickerControllerOriginalImage**——提供一个包含原始（未编辑）图像内容的 UIImage 实例。

-   **UIImagePickerControllerEditedImage**——提供图像的编辑版本，其中包含用户所选的图片部分。返回的 UIImage 较小，尺寸适合设备屏幕。

-   **UIImagePickerControllerReferenceURL**——为所选资源指定一个文件系统 URL。无论用户是否裁剪或修剪过某个资源，该 URL 始终指向项目的原始版本。

-   **UIImagePickerControllerMediaMetadata**——提供在图像选择器内拍摄的照片的元数据。

配方 8-1 通过若干步骤，从信息字典的内容出发生成恢复后的图像。首先，它检查字典中是否包含编辑版本。如果没有找到，则访问原始图像。如果这也失败，它会获取引用 URL 并尝试通过资源库加载它。通常，在这些步骤结束时，应用程序会得到一个有效的图像实例可供使用。如果没有，它会记录一个错误并返回。

最后，在委托回调中结束工作之前，不要忘记关闭以模态方式呈现的控制器。

### 注意

就用户交互动物学而言，UIImagePickerController 是一头奶牛。它加载缓慢，会急切地消耗应用程序内存，还会花额外的时间反刍。在设计应用时请留意这些局限，不要试图去掀翻你的图像选择器。

## 配方 8-1 选择图像

```
#define IS_IPHONE (UI_USER_INTERFACE_IDIOM() == \
UIUserInterfaceIdiomPhone)

// Dismiss the picker
- (void)performDismiss
{
    if (IS_IPHONE)
    {
        [self dismissViewControllerAnimated:YES completion:nil];
    }
    else
    {
        [popover dismissPopoverAnimated:YES];
        popover = nil;
    }
}

// Present the picker
- (void)presentViewController:
(UIViewController *)viewControllerToPresent
{
    if (IS_IPHONE)
    {
        [self presentViewController:viewControllerToPresent
                           animated:YES completion:nil];
    }
    else
    {
        // Workaround to an Apple crasher when asking for asset
        // library authorization with a popover displayed
        ALAssetsLibrary * assetsLibrary =
        [[ALAssetsLibrary alloc] init];
        ALAuthorizationStatus authStatus;

        if (NSFoundationVersionNumber >
            NSFoundationVersionNumber_iOS_6_0)
        {
            authStatus = [ALAssetsLibrary authorizationStatus];
        }
        else
        {
            authStatus = ALAuthorizationStatusAuthorized;
        }

        if (authStatus == ALAuthorizationStatusAuthorized)
        {
            popover = [[UIPopoverController alloc]
                       initWithContentViewController:viewControllerToPresent];
            popover.delegate = self;
            [popover presentPopoverFromBarButtonItem:
            self.navigationItem.rightBarButtonItem
            permittedArrowDirections:UIPopoverArrowDirectionAny
```

```
animated:YES);
else if (authStatus == ALAuthorizationStatusNotDetermined)
{
    // Force authorization
    [assetsLibrary enumerateGroupsWithTypes:ALAssetsGroupAll
        usingBlock:^(ALAssetsGroup *group, BOOL *stop) {
        // If authorized, catch the final iteration
        // and display popover
        if (group == nil)
        {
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
    }
failureBlock:nil];
}
}
```

```
// Popover was dismissed
- (void)popoverControllerDidDismissPopover:
    (UIPopoverController *)aPopoverController
{
    popover = nil;
}
```

```
// Retrieve an image from an asset URL
- (void)loadImageFromAssetURL:(NSURL *)assetURL
    into:(UIImage **)image
{
    ALAssetsLibrary *library = [[ALAssetsLibrary alloc] init];
    ALAssetsLibraryAssetForURLResultBlock resultsBlock =
    ^(ALAsset *asset)
    {
        ALAssetRepresentation *assetRepresentation =
            [asset defaultRepresentation];
        CGImageRef cgImage =
```

```
[assetRepresentation CGImageWithOptions:nil];
CFRetain(cgImage); // Thanks, Oliver Drobnik
if (image) image = [UIImage imageWithCGImage:cgImage];
CFRelease(cgImage);
};
ALAssetsLibraryAccessFailureBlock failureBlock =
^(NSError * __strong error)
{
NSLog(@"Error retrieving asset from url: %@",
error.localizedFailureReason);
};
[library assetForURL:assetURL
resultBlock:resultsBlock failureBlock:failureBlock];
}
```

```
// Update image and for iPhone, dismiss the controller
-(void)imagePickerController:(UIImagePickerController *)picker
didFinishPickingMediaWithInfo:(NSDictionary *)info
{
```

```
// Use the edited image if available
__autoreleasing UIImage *image =
info[UIImagePickerControllerEditedImage];
```

```
// If not, grab the original image
if (!image)
{
image = info[UIImagePickerControllerOriginalImage];
```

```
// If still no luck, check for an asset URL
NSURL *assetURL = info[UIImagePickerControllerReferenceURL];
if (image && assetURL)
{
NSLog(@"Cannot retrieve an image from the selected item. Giving up.");
}
else if (!image)
{
// Retrieve the image from the asset library
[self loadImageFromAssetURL:assetURL into:&image];
}
```

```
// Display the image
if (image)
{
imageView.image = image;
```

```
if (IS_IPHONE)
{
[self performDismiss];
}
```

```
// iPhone-like devices only: dismiss the picker with cancel button
- (void)imagePickerControllerDidCancel:
(UIImagePickerController *)picker
{
    [self performDismiss];
}

- (void)pickImage
{
    if (popover) return;

    // Create and initialize the picker
    UIImagePickerController *picker =
    [[UIImagePickerController alloc] init];
    picker.sourceType =
    UIImagePickerControllerSourceTypePhotoLibrary;
    picker.allowsEditing = editSwitch.isOn;
    picker.delegate = self;

    [self presentViewController:picker];
}
```

### 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章对应的文件夹。

## 配方：拍摄照片

除了选择图片之外，图像选择器控制器还让你能够使用设备内置的摄像头拍摄照片。由于并非所有 iOS 设备都配备摄像头（特别是较旧的 iPod touch 和 iPad 设备），请先检查运行该应用程序的设备是否支持使用摄像头：

```
if ([UIImagePickerController isSourceTypeAvailable:
UIImagePickerControllerSourceTypeCamera]) ...
```

规则是这样的：绝不要为没有摄像头的设备提供基于摄像头的功能。尽管 iOS 7 只部署在已配备摄像头的设备上，但除了 Apple 之外没有人知道未来会发布什么硬件。尽管听起来不太可能，但 Apple 完全可能推出没有摄像头的新机型。在 Apple 另有说明之前，请假定即使在现代 iOS 版本下，也存在无摄像头系统的可能性。此外，请假定对于配备摄像头、但其来源已通过某种未来的系统设置被禁用的设备，该方法将准确报告其状态。

