

// 允许用户使用视频编辑器编辑媒体
- (void)editVideo
{
    if ([UIImageVideoEditorController canEditVideoAtPath:mediaURL.path])
    {
        self.title = @"Cannot Edit Video";
        self.navigationItem.rightBarButtonItem =
            BARBUTTON(@"Pick", @selector(pickVideo));
        return;
    }
}
UIImageVideoEditorController *editor =
    [[UIImageVideoEditorController alloc] init];
editor.videoPath = mediaURL.path;
editor.delegate = self;
[self presentViewController:editor];
}

// 用户已选择视频。提供编辑按钮。
- (void)imagePickerController:(UIImagePickerController *)picker
    didFinishPickingMediaWithInfo:(NSDictionary *)info
{
    [self performDismissal];

    // 存储视频 URL 并显示“编辑”按钮
    mediaURL = info[UIImagePickerControllerMediaURL];
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Edit", @selector(editMedia));
}

## 获取本食谱的代码

若要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。

## 食谱：通过电子邮件发送图片

Message UI 框架允许用户在应用程序内撰写电子邮件和短信。与访问相机和图片选择器类似，首先检查用户设备是否已启用这些服务。一个简单的测试即可确定邮件是否已启用：

```
[MFMailComposeViewController canSendMail]
```

当邮件功能启用时，用户可以通过 MFMailComposeViewController 的实例发送照片。短信则通过 MFMessageComposeViewController 的实例发送。

食谱 8-7 使用此撰写类创建一个包含用户拍摄照片的新邮件项。邮件撰写控制器在 iPhone 系列和 iPad 上作为模态呈现的客户端运行效果最佳。你的主视图控制器呈现它，并通过委托回调等待结果。

## 创建消息内容

撰写控制器的属性允许你以编程方式构建消息，包括收件人/抄送/密送和附件。食谱 8-7 演示了创建一个带有附件的简单 HTML 消息。属性几乎总是可选的。通过 setSubject: 和 setMessageBody: 定义主题和正文内容。每种方法都接受字符串作为参数。

如果“收件人”未赋值，用户将看到一个未指定收件人的消息。想要预填此字段的情况包括添加呼叫功能，如“报告错误”或“向开发人员发送反馈”，或者当你在设置中允许用户选择首选收件人时。

创建附件需要稍多一些工作。要添加附件，你需要提供邮件客户端预期的所有文件组件。提供数据（通过 NSData 对象）、MIME 类型（字符串）和文件名（另一个字符串）。使用 UIImagePNGRepresentation() 函数获取图像数据。此函数可能需要一些时间来工作，因此请预期消息视图出现前会有轻微延迟。

此食谱使用硬编码的 MIME 类型 image/jpeg。如果你想发送其他数据类型，可以通过常见的文件扩展名向 iOS 查询 MIME 类型。使用在移动核心服务框架中定义的 UTTypeCopyPreferredTagWithClass()，如下面的方法所示：

```
#import <MobileCoreServices/UTType.h>
- (NSString *)mimeTypeForExtension:(NSString *)ext
{
    // 请求文件扩展名的 UTI
    CFStringRef uti = UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassFilenameExtension,
        (__bridge CFStringRef)ext, NULL);
    if (!uti) return nil;

    // 请求该 UTI 的 MIME 文件类型，
    // 对于无法识别的 MIME 类型可能返回 nil
    NSString *mimeType = (__bridge_transfer NSString *)
    UTTypeCopyPreferredTagWithClass(uti, kUTTagClassMIMEType);
    CFRelease(uti);
    return mimeType;
}
```

此方法根据传入的文件扩展名返回标准 MIME 类型，例如
.jpg、.png、.txt、.html 等。请务必测试该方法是否返回 nil，因为
iOS 内置的扩展名-MIME 类型匹配知识库是有限的。或者，
在互联网上搜索正确的 MIME 表示形式，并手动将它们添加到你的项目中。

电子邮件使用你指定的文件名来命名你发送的传输数据。你可以使用任何你喜欢的名字。这里，名字被设置为 pickerimage.jpg。因为只是在发送数据，你发送的内容和你分配的名字之间没有真正的联系：

```
[mvc addAttachmentData:UIImagePNGRepresentation(image)
mimeType:@"image/jpeg" filename:@"pickerimage.jpg"];
```

## 注意

当你使用 iOS 邮件撰写器时，附件会出现在发送邮件的末尾。苹果
没有提供在 HTML 文本流程中嵌入图像的方法。这是由于苹果和微软
表示方式的差异所致。

## 食谱 8-7 通过电子邮件发送图片

```
- (void)mailComposeController:
(MFMailComposeViewController *)controller
didFinishWithResult:(MFMailComposeResult)result
error:(NSError *)error
{
    // 完成撰写器细节
    [self performDismissal];
    switch (result)
    {
    case MFMailComposeResultCancelled:
        NSLog(@"Mail was cancelled");
        break;
    case MFMailComposeResultFailed:
        NSLog(@"Mail failed");
        break;
    case MFMailComposeResultSaved:
        NSLog(@"Mail was saved");
        break;
    case MFMailComposeResultSent:
        NSLog(@"Mail was sent");
        break;
    default:
        break;
    }
}

- (void)sendImage
{
    UIImage *image = imageView.image;
    if (!image) return;

    // 自定义电子邮件
    MFMailComposeViewController *mvc =
    [[MFMailComposeViewController alloc] init];
    mvc.mailComposeDelegate = self;

    // 设置主题
    [mvc setSubject:@"Here's a great photo!"];

    // 创建预填的正文
    NSString *body = @"<h1>Look this out!</h1>
<p>I snapped this image from the
<code>UIImagePickerController</code>.</p>";
    [mvc setMessageBody:body isHTML:YES];

    // 添加附件
    [mvc addAttachmentData:UIImageJPEGRepresentation(image, 1.0f)
    mimeType:@"image/jpeg" filename:@"pickerImage.jpg"];

    // 显示邮件撰写控制器
    [self presentViewController:mvc animated:YES completion:nil];
}
```

## 获取本食谱的代码

若要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。

## 食谱：发送短信

从应用程序发送短信比发送电子邮件更容易。该特定控制器如图 8-4 所示。与邮件一样，首先确保该 iOS 设备上存在此功能并声明 MFMessageComposeViewControllerDelegate 协议：

```
[MFMessageComposeViewController canSendText];
```

通过监听 MFMessageComposeViewControllerTextMessageAvailabilityDidChangeNotification 通知来监控短信支持的可用性，这可能会随时间变化。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_372_0.png)

图 8-4 消息撰写视图控制器。

食谱 8-8 创建新控制器并设置其 messageComposeDelegate 和正文。如果你知道预期的收件人，可以通过传递电话号码字符串数组来预填该字段。按你喜欢的方式显示控制器并等待委托回调，在那里将其关闭。

在 iOS 7 中，消息撰写器现在支持附件。在添加你的附件之前，务必使用 MFMessageComposeViewController 类方法 canSendAttachments 检查可用性。食谱 8-8 在支持的情况下向消息中添加图像。

## 食谱 8-8 发送短信

```
- (void)messageComposeViewController:
(MFMessageComposeViewController *)controller
didFinishWithResult:(MFMessageComposeResult)result
{
    [self performDismissal];
    switch (result) {
    case MFMessageComposeResultCancelled:
        NSLog(@"Message was cancelled");
        break;
    case MFMessageComposeResultFailed:
        NSLog(@"Message failed");
        break;
    case MFMessageComposeResultSent:
        NSLog(@"Message was sent");
        break;
    default:
        break;
    }
}

-(void)sendMessage
{
    MFMessageComposeViewController *mvc =
    [[MFMessageComposeViewController alloc] init];
    mvc.messageComposeDelegate = self;

    if ([MFMessageComposeViewController canSendAttachments])
    {
        [mvc addAttachmentData:
        UIImagePNGRepresentation([UIImage
        imageNamed:@"BookCover"])
        typeIdentifier:@"png" filename:@"BookCover.png"];
    }

    mvc.body = @"I'm reading the iOS Developer's Cookbook";
    [self presentViewController:mvc];
}

-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    if ([MFMessageComposeViewController canSendText])
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Send", @selector(sendMessage));

    else
    self.title = @"Cannot send texts";
}
```

## 获取本食谱的代码

若要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 8 章的文件夹。

