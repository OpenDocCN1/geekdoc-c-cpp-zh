

> 与上一节中 Google Maps 示例的情况一样，在模拟器中，本示例中的链接会打开 Safari 并通过其播放视频，而在设备上，它会打开 YouTube 应用程序。

## 打开 iTunes Store 和 App Store

要在应用程序中打开 iTunes Store 和 App Store，您使用的 URL 与在桌面上使用 iTunes 或 App Store 时预期使用的 URL 相同。使用此代码，您无需告诉应用程序打开哪个商店；设备会根据其使用的 URL 自行决定。

```
// This appStoreUrl will open up the App Store.
var appStoreString =
    @"http://itunes.apple.com/gb/app/linked-app/id342467961?mt=8";
var appStoreUrl = NSURL.FromString(appStoreString);

// This iTunesUrl will open up the iTunes Store.
var iTunesString = @"http://itunes.apple.com/gb/album/efloresce/id27518899";
var iTunesUrl = NSURL.FromString(iTunesString);
UIApplication.SharedApplication.OpenUrl(iTunesUrl);
```

## 第三方应用程序集成

除了从自己的应用中打开原生 Apple 应用程序外，您还可以打开由第三方公司编写的应用程序。这些第三方应用程序需要可选地公开一个协议，以允许与其他应用程序进行此类交互（此方法将在下一节中解释）。由于应用程序可以自行选择如何实现协议，它们还需要提供有关如何使用其协议的文档。

查找特定应用程序的网站，然后了解如何实现其协议可能非常困难。幸运的是，一个名为 www.handleopenurl.com 的网站为此提供了绝佳资源。这是一个社区驱动的网站，您可以轻松搜索可能想要与之交互的应用程序。以下示例展示了如何与 App Store 中提供的两个免费应用程序进行交互。

## 与 Google Earth 的简单集成

iPhone 上的 Google Earth 是您可能已经熟悉的桌面版 Google Earth 程序的一个版本。使用 www.handleopenurl.com 上找到的信息，您可以看到，要打开 Google Earth 应用程序，必须使用 comgoogearth:// 协议。由于您无法依赖用户已安装该应用程序，甚至无法依赖其拥有允许您调用它的版本，因此可以使用 CanOpenUrl 方法来确定这一点。当您希望在上下文中显示打开应用程序的链接，但仅在知道该应用程序存在于设备上时才显示，这个当前 UIApplication 实例上的静态方法会很有用。以下代码展示了如何使用它：

```
var application = UIApplication.SharedApplication;
var url = NSURL.FromString("comgooglemaps:");
if (application.CanOpenUrl(url))
{
    // Show button to open Google Earth app.
}
```

由于您之前在本章中已经了解过 Apple 应用程序协议，加载 Google Earth 的工作方式与您预期的一致，您可以使用以下示例来调用它：

```
var url = NSURL.FromString("comgooglemaps:");
UIApplication.SharedApplication.OpenUrl(url);
```

## 与 Skype 的进一步集成

与 Google Earth 应用程序不同，当您想在 iPhone 上打开应用程序时，Skype 应用程序提供几个不同的选项供您选择。Skype 开发者区域发布了一份 Windows 版 Skype 将处理的 URL 列表（有关完整列表，请参见 `http://bit.ly/skypeopenurl`），但它没有提及 iPhone 上处理的任何 URL。经过一些尝试和错误，该列表中可在 iPhone 应用中完成正确操作的 URL 显示在表 11-1 中。任何以 `skype:` 开头的 URL 都将无论何种情况都打开该应用。

## 表 11-1：Skype iPhone URL

| URL | 操作 |
| :--- | :--- |
| skype: | 打开 Skype 应用程序 |
| skype:echo123?call | 呼叫用户 echo123 |
| skype:echo123?chat | 与用户 echo123 开始聊天 |

由于没有官方声明说明 Skype iPhone 应用在 URL 结构方面支持什么，这可能会随时更改且不另行通知。可能会添加支持更多功能的额外 URL，因此最好不要过度依赖这些现有 URL。

## 接受来自其他应用程序的调用

让您的应用程序能够打开其他应用程序非常有用；但是，允许您的应用程序被其他应用程序打开可以创造许多其他有用的情况。

## 配置您的 Info.plist 文件

要允许其他应用程序打开您的应用程序，您需要更新 Info.plist 文件。.plist 文件本质上是一个由描述应用程序信息的键值对组成的 XML 文件。第 8 章对此进行了更详细的介绍。MonoDevelop 在您构建和运行应用程序时会为您生成此文件，但如果您想添加自定义设置，则需要从头开始创建。为此，右键单击您的项目，然后转到“添加 > 新建文件”，如图 11-1 所示。

此时将出现“新建文件”模板对话框。选择 iPhone 应用程序清单模板图标（见图 11-2）。您会注意到它已经命名为 Info.plist。

双击 Info.plist 文件会弹出 Apple 的属性列表编辑器。该程序有助于向 .plist 文件添加父级和子级 XML 节点。为了确保您的应用程序能正确响应来自其他应用程序的传入调用，您需要向 .plist 文件添加 URL 类型的父节点。您还需要添加一个 URL 标识符字符串。当您调用其打开 URL 方案时，此值会发送到应用程序——本章后面将对此作更清晰的说明。通常，您会为 URL 标识符值使用反向域名键（例如，com.christnr.myapp）。除了添加 URL 标识符外，您还需要在 URL 方案中添加一个节点。URL 方案是其他应用程序在寻址您的应用程序时调用的协议，例如 skype 或 comgooglemaps。对于本示例，方案是 myapp:。由于 myapp 可能不是一个非常唯一的方案，最好也将您的 URL 标识符用作备用方案，以防发生冲突。图 11-3 显示了您的 .plist 文件应有的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_267_0.png)

图 11-1

![](img/8b5a616556444d23bb432b7d662a9d57_267_1.png)

图 11-2

![](img/8b5a616556444d23bb432b7d662a9d57_268_0.png)

图 11-3

我常常发现属性列表编辑器有点难以使用，而且很难让它完全按照我的意愿工作。幸运的是，plist 文件只是简单的 XML 文件——如果您在普通文本编辑器中打开文件，可以轻松以这种方式修改文件。清单 11-1 是先前所示的 Info.plist 文件的原始文本示例。

## 清单 11-1：原始 Info.plist 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleURLTypes</key>
    <array>
        <dict>
            <key>CFBundleURLName</key>
            <string>com.chrisrt.myApp</string>
            <key>CFBundleURLSchemes</key>
            <array>
                <string>com.christry.myapp</string>
                <string>myapp:string</string>
            </array>
        </dict>
    </array>
</dict>
</plist>
```

您可以在下载的清单 11-2 文件夹中的文件中找到此 Info.plist 文件。

在 XML 中，您可以看到可以定义键、字典和数组。在此示例中，您可以看到两个键 CFBundleURLName 和 CFBundleURLSchemes 被包装在 CFBundleURLTypes 数组中。这会设置应用程序以监听提供的 URL 方案的请求，并且由于 CFBundleURLSchemes 值是一个数组，您可以为应用程序设置多个 URL 方案以供其监听。设置完成后，保存文件，然后您就可以在代码中监听它了。

## 实现 OpenURL 方案

如果您已经摆弄过 UIApplication.SharedApplication 对象，可能已经注意到公开了 HandleOpenURL 事件。在 iPhone SDK 的第二个版本中，此方法是处理带有打开 URL 方案的传入请求的推荐方式。在最新版本的 iPhone SDK（撰写时为版本 3.1.3）中，HandleOpenURL 方法已被带有 NSDictionary 参数 options 的 FinishedLaunching 方法所取代。此方法被引入作为处理应用程序启动、处理打开 URL 和处理 Apple 推送通知服务 (APNS) 请求的事实标准。此方法是 MonoDevelop iPhone 模板中使用的默认 FinishedLaunching 方法，因此您不需要更改任何代码来添加它。

当一个应用程序调用您的应用程序时，options 字典包含两个键值对：UIApplicationLaunchOptionsURLKey 和 UIApplicationLaunchOptionsSourceApplicationKey。清单 11-2 展示了如何提取用于调用您的应用程序的 URL，以及如何确定调用源。

```
LISTING 11-2: Extract open URL information
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    if (options != null)
    {
        var urlOptionKey = new NSString("UIApplicationLaunchOptionsURLKey");
        var urlSourceKey = new NSString("UIApplicationLaunchOptionsSourceApplicationKey");
        var url = (NSURL) options[urlOptionKey];
        var source = (options[urlSourceKey]).ToString();
        // Grab information from NSURL object.
        Console.WriteLine ("URL = " + url.AbsoluteString);
        // The URL Identifier from the app that called this app.
        Console.WriteLine ("Source = " + source);
    }
    ...
}
```

您收回的 URL 可以通过提取相关信息来解析，以便在您的应用程序中启用深度链接。要测试此功能是否正常工作以及您的应用程序是否按预期打开，可以在模拟器中使用 Safari 作为调用 URL 的方式。为此，您需要在 Safari 应用的地址栏中输入 URL，这将关闭 Safari 并打开您的应用程序。这适用于先前提到的所有 URL 和协议。

## 与通讯录集成

通讯录是现有 iPhone 功能的关键部分。这是用户可能在手机上存储的所有联系人所在的位置。在您的应用程序中访问此信息可能非常有用。例如，您可能希望允许用户查看他们的朋友列表，以便他们可以向您的应用程序发送链接。

