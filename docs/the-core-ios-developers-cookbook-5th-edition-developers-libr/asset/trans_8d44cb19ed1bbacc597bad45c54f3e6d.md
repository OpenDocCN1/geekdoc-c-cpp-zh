

令人意外的是，选择器本身并不会裁剪视频。相反，它会在 info 字典中返回四个条目：

-   `UIImagePickerControllerMediaURL`
-   `UIImagePickerControllerMediaType`
-   `_UIImagePickerControllerVideoEditingStart`
-   `_UIImagePickerControllerVideoEditingEnd`

媒体 URL 指向未裁剪的视频，该视频存储在沙盒内的一个临时文件夹中。视频的起点和终点是 NSNumber，其中包含用户使用那些黄色编辑条所选定的偏移量。媒体类型是 public.movie。

如果你把视频保存到资料库（如配方 8-3 所示），它保存的是未经编辑的版本，这既不是你的用户所期望的，也不是你想要的。iOS SDK 提供了两种编辑视频的方式。配方 8-5 演示了如何使用 AV Foundation 框架来响应视频图像选择器返回的编辑请求。配方 8-6 向你展示如何从资料库中选取视频，并使用 UIVideoEditorController 进行编辑。

## AV Foundation 与 Core Media

本配方需要访问两个非常专门的模块。AV Foundation 模块提供了一个支持媒体处理的 Objective-C 接口。Core Media 使用底层的 C 接口来描述媒体属性。二者结合起来，提供了 Mac 上 QuickTime 媒体体验的 iOS 版本。请在本配方的源文件中导入这两个模块。

配方 8-5 首先从图像选择器的 info 字典中取回媒体 URL。该 URL 指向图像选择器在沙盒中创建的临时文件。配方会据此创建一个新的 AV 资源 URL。接下来，它创建导出范围，即视频中应当被保存到资料库的那些时间点。它通过 Core Media 的 CMTimeRange 结构来完成，用 info 字典中的起始时间和结束时间来构建它。CMTimeMakeWithSeconds() 函数接受两个参数：一个时间和一个比例因子。本配方使用因子 1，从而保留精确的时间。

导出会话允许你的应用把数据重新保存回文件系统。该会话并不会把视频保存到资料库；那是另一个独立的步骤。会话会把裁剪后的视频导出到沙盒 tmp 文件夹中的一个本地文件，与最初拍摄的视频放在一起。要创建导出会话，先分配它，然后设置其资源和质量。

配方 8-5 把裁剪后的视频保存到一个新路径。这个路径与它读取的路径完全相同，只是在核心文件名后加了“-trimmed”。导出会话使用这个路径来设置其输出 URL，使用导出范围来指定要包含的时间区间，并选择 QuickTime 电影作为输出文件类型。这样它就可以开始处理视频了。导出会话会异步执行文件导出，使用所传入资源（asset）的属性和内容。

当裁剪后的影片完成时，把它保存到中央媒体资料库。配方 8-5 在导出会话的完成块中完成这一操作。

## 配方 8-5 使用 AV Foundation 裁剪视频

```
-(void)trimVideo:(NSDictionary *)info
{
    // retrieve video URL
    NSURL *mediaURL =
    info[UIImagePickerControllerMediaURL];
    AVURLAsset *asset =
    [AVURLAsset URLAssetWithURL:mediaURL options:nil];  //
    // Create the export range
    CMTime startTime =
    CMTimeMakeWithSeconds(6, 1);
    CMTime endTime =
    CMTimeMakeWithSeconds(editingEnd, 1);
    CMTimeRange exportRange =
    CMTimeRangeFromTimeToTime(startTime, endTime);
    // Create a trimmed version URL: file:originalpath-trimmed.mov
    NSString *urlPath = mediaURL.path;
    NSString *extension = urlPath.pathExtension;
    NSString *base = [urlPath stringByDeletingPathExtension];
    NSString *newPath = [NSString stringWithFormat:
    @"%@-trimmed.%@", base, extension];
    NSURL *fileURL = [NSURL fileURLWithPath:newPath];
    // Establish an export session
    AVAssetExportSession *session =
    [[AVAssetExportSession alloc]
    initWithAsset:asset
    presetName:AVAssetExportPresetMediumQuality];
    session.outputURL = fileURL;
    session.outputFileType = AVFileTypeQuickTimeMovie;
    session.timeRange = exportRange;
    // Perform the export
    [session exportAsynchronouslyWithCompletionHandler:^{
    if (session.status ==
    AVAssetExportSessionStatusCompleted)
    {
    [self saveVideo:fileURL];
    } else if (session.status ==
    AVAssetExportSessionStatusFailed)
    NSLog(@"AV export session failed");
    else
    NSLog(@"Export session status: %d", session.status);
}];
}
```

## 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中打开 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章对应的文件夹。

## 配方：选取与编辑视频

如配方 8-6 所示，你可以使用图像选择器类来选择视频，也可以用它来选择图像。所需的只是对媒体类型属性稍作修改。像平常一样把选择器的源类型设置为照片资料库或已保存的照片相册，但要限制 media types 属性。下面的代码片段展示了如何设置媒体类型，以请求一个只呈现视频资源的选择器：

```
picker.sourceType = UIImagePickerControllerSourceTypePhotoLibrary;
picker.mediaTypes = @[(NSString *)kUTTypeMovie];
```

一旦用户选中一个视频，配方 8-6 便进入编辑模式。务必检查该视频资源是否可以被修改。调用 UIImagePickerController 的类方法 canEditVideoAtPath:。它返回一个布尔值，指示该视频是否与编辑控制器兼容：

```
if ([UIImagePickerController canEditVideoAtPath:vpath]) ...
```

如果兼容，就分配一个新的视频编辑器。UIVideoEditorController 类提供了一个系统提供的界面，允许用户交互式地裁剪视频。设置它的 delegate 和 videoPath 属性，然后将其呈现出来。（这个类也可以通过 videoQuality 属性把数据重新编码为较低的质量。）

编辑器使用一组委托回调，它们与 UIImagePickerController 类所用的回调相似但并不完全相同。回调包括处理成功、失败和用户取消的方法：

-   videoEditorController:didSaveEditedVideoToPath:
-   videoEditorController:didFailWithError:
-   videoEditorControllerDidCancel:

只有当用户在视频编辑器内点击“取消”按钮时才会发生取消。点击弹出框（popover）外部会关闭编辑器，但不会调用回调。对于取消和失败两种情况，配方 8-6 都会通过重置其界面来响应，从而允许用户选取另一个视频。

当用户完成视频编辑并点击“使用”时，会触发成功回调。控制器会把裁剪后的视频保存到一个临时路径，并调用 did-save 方法。不要把这个“保存”与把项目存储到你的照片资料库混为一谈；这个路径位于应用沙盒的 tmp 文件夹中。如果你不对这些数据做任何处理，iOS 会在设备下次重启时删除它。越过这一步之后，配方 8-6 会提供一个按钮，使用配方 8-3 中介绍的保存到资料库功能，把裁剪后的数据保存到共享的 iOS 照片相册中。

## 配方 8-6 使用视频编辑控制器

```
// The edited video is now stored in the local tmp folder
// (void)videoEditorController:(UIVideoEditorController *)editor
// didSaveEditedVideoToPath:(NSString *)editedVideoPath
{
    [self performDismiss];

    // Update the working URL and present the Save button
    mediaURL = [NSURL URLWithString:editedVideoPath];
    self.navigationItem.leftBarButtonItem =
        BARBUTTON(@"Save", @selector(saveVideo));
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Pick", @selector(pickVideo));
}
```

```
// Handle failed edit
// (void)videoEditorController:(UIVideoEditorController *)editor
// didFailWithError:(NSError *)error
{
    [self performDismiss];
    mediaURL = nil;
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Pick", @selector(pickVideo));
    self.navigationItem.leftBarButtonItem = nil;
    NSLog(@"Video edit failed: %@", error.localizedFailureReason);
}
```

```
// Handle cancel by returning to Pick state
// (void)videoEditorControllerDidCancel:
// (UIVideoEditorController *)editor
{
    [self performDismiss];
    mediaURL = nil;
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Pick", @selector(pickVideo));
    self.navigationItem.leftBarButtonItem = nil;
}
```

