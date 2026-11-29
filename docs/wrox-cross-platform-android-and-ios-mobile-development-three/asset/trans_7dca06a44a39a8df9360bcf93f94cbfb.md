

> 您可能会注意到我们在这里使用的是 NSUrl.FromString()，而不是简单地使用 new NSUrl()。这是因为如果出现错误，使用构造函数会抛出异常，而 FromString 则会返回 null。

您可以通过使用 UIWebView 直接在应用程序中包含网站，而无需关闭应用程序，从而实现类似的解决方案。本书在第 4 章中已对此进行过介绍。

## 打开电子邮件

打开电子邮件的工作方式与您预期的 mailto: 协议非常相似：

```
var url = NSUrl.FromString("mailto:chris@example.com");
UIApplication.SharedApplication.OpenUrl(url)
```

> 哎呀。这段代码在模拟器中无法运行。模拟器不具备邮件功能，因此您需要在设备上测试这段代码。您会发现，拨打电话、发送短信以及与其他应用程序交互也是如此，这些应用程序可能未安装在设备上，包括第三方应用。
>
> OpenUrl 方法会返回一个布尔值，告诉您该方法是否成功运行。当方法未成功运行时，您应使用此信息显示适当的错误消息。

正如 mailto: 协议所规定的，您还可以传入其他命令：bcc、cc、subject 和 body。这会填充标准邮件模板中的必要字段。通常与 mailto: 协议一起使用的 from 命令会被 iPhone SDK 忽略，因此无法使用。以下是使用这些额外命令的示例：

```
var url = NSUrl.FromString("mailto:chris@example.com?cc=other@example.com
&subject=Wrox&body=Monotouch");
UIApplication.SharedApplication.OpenUrl(url);
```

## 拨打电话

使用 tel: 协议，您可以通过以下 NSUrl 示例使用 iPhone 的内置电话功能。此示例显示号码中的连字符，必要时会自动将其删除。

```
var url = NSUrl.FromString("tel:+1-408-867-5309");
UIApplication.SharedApplication.OpenUrl(url);
```

## 发送短信/SMS 消息

sms: 协议使您能够打开“消息”应用程序，并向指定号码发送新消息。没有选项可以将预定义消息传入新短信。第一个代码示例展示了如何仅在设备上打开短信列表：

```
var url = NSUrl.FromString("sms:");
UIApplication.SharedApplication.OpenUrl(url);
```

下一个示例展示了如何使用传入的号码打开新短信：

```
var url = NSUrl.FromString("sms:1-408-537-6309");
UIApplication.SharedApplication.OpenUrl(url);
```

## 在地图应用程序中打开位置

要从原生 iPhone 应用程序中加载地图应用程序，您只需使用指向 Google Maps 的普通网站链接。在创建 Google Maps URL 时，可使用一些查询字符串参数，例如 q 用于搜索查询，saddr 和 daddr 分别用于源地址和目标地址。此示例加载了英国曼彻斯特的地图：

```
var url = NSUrl.FromString("http://maps.google.com/maps?q=Manchester,UK");
UIApplication.SharedApplication.OpenUrl(url);
```

> 如果在模拟器中运行此代码，由于模拟器没有 Google Maps 应用程序，地图将在 Safari 中加载。在设备上，链接将在 Google Maps 应用程序中加载。

MapKit API 还提供了在不关闭应用程序的情况下在自己的应用程序中包含网站的功能。您可以在第 7 章中了解如何使用此功能。

## 打开 YouTube 视频

与之前地图示例中看到的一样，您只需使用普通 URL 即可打开地图应用程序；当您想要播放 YouTube 视频时，原理也是一样的。您可以使用以下示例代码中的两个 YouTube URL 之一。您需要使用视频标识符来播放视频。以下代码片段中的两个变量——youTubeUrl1 和 youTubeUrl2——展示了可以打开 YouTube 视频的两种不同类型 URL 的示例。

```
var videoId = "QHy0nBYwIKM";
var youTubeUrl1 =
    String.Format("http://youtube.com/watch?v={0}", videoId);
var youTubeUrl2 =
    String.Format("http://youtube.com/v/{0}", videoId);
var url = NSUrl.FromString(youTubeUrl2)
UIApplication.SharedApplication.OpenUrl(url);
```

> 与前一节中 Google Maps 示例的情况一样，在模拟器中，此示例中的链接会打开 Safari 并通过其播放视频，而在设备上，它会打开 YouTube 应用程序。

## 打开 iTunes Store 和 App Store

要在应用程序中打开 iTunes Store 和 App Store，您使用的 URL 与在桌面上使用 iTunes 或 App Store 时预期使用的 URL 相同。使用此代码，您无需告诉应用程序打开哪个商店；设备会根据其使用的 URL 自行决定。

```
// This appStoreUrl will open up the AppStore.
var appStoreString =
    "http://itunes.apple.com/gb/app/linked-app/id342467961?mt=8";
var appStoreUrl = NSUrl.FromString(appStoreString);

// This iTunesUrl will open up the iTunes Store.
var iTunesString = "http://itunes.apple.com/gb/album/effloresce/id27518899";
var iTunesUrl = NSUrl.FromString(iTunesString);
UIApplication.SharedApplication.OpenUrl(iTunesUrl);
```

## 第三方应用程序集成

除了从自己的应用程序中打开原生 Apple 应用程序外，您还可以打开由第三方公司编写的应用程序。这些第三方应用程序需要可选择地公开一个协议，以允许与其他应用程序进行此类交互（此方法将在下一节中介绍）。由于应用程序可以自行选择如何实现协议，因此它们还需要提供有关如何使用其协议的文档。

查找特定应用程序的网站，然后了解如何实现其协议可能非常困难。幸运的是，名为 www.handleopenurl.com 的网站为此提供了一个很好的资源。这是一个社区驱动的网站，您可以轻松搜索可能想要与之交互的应用程序。以下示例展示了如何与 App Store 中提供的两个免费应用程序进行交互。

## 与 Google Earth 进行简单集成

iPhone 上的 Google Earth 是您可能已经熟悉的桌面版 Google Earth 程序的一个版本。使用 www.handleopenurl.com 上找到的信息，您可以看到，要打开 Google Earth 应用程序，必须使用 comgoogearth: 协议。由于您无法依赖用户已安装该应用程序，甚至无法依赖其拥有允许您调用它的版本，因此您可以使用 CanOpenUrl 方法来确定这一点。当您希望在上下文中显示打开应用程序的链接，但仅在知道该应用程序存在于设备上时才显示，当前 UIApplication 实例上的此静态方法非常有用。以下代码展示了如何使用此方法：

```
var application = UIApplication.SharedApplication;
var url = NSUrl.FromString("comgoogearth:");
if (application.CanOpenUrl(url))
{
    // Show button to open Google Earth app.
}
```

由于您之前已经在本章中了解了 Apple 应用程序协议，加载 Google Earth 的工作方式与您预期的一样，您可以使用以下示例来调用它：

```
var url = NSUrl.FromString("comgoogearth:");
UIApplication.SharedApplication.OpenUrl(url);
```

## 与 Skype 进行进一步集成

与 Google Earth 应用程序不同，当您想要在 iPhone 上打开 Skype 应用程序时，Skype 应用程序提供了几个不同的选项供您选择。Skype 开发者区发布了一份 Windows 版 Skype 将处理的 URL 列表（有关完整列表，请参见 http://bit.ly/skypeopenurl），但未提及 iPhone 上处理的任何 URL。经过一些试错，该列表中可在 iPhone 应用中完成正确操作的 URL 显示在表 11-1 中。任何以 skype: 开头的 URL 都会打开该应用程序。

### 表 11-1：Skype iPhone URL

| URL | 操作 |
|---|---|
| skype: | 打开 Skype 应用程序 |
| skype:echo123?call | 呼叫用户 echo123 |
| skype:echo123?chat | 与用户 echo123 开始聊天 |

由于没有官方声明说明 Skype iPhone 应用程序在 URL 结构方面支持什么，这可能会随时更改且不另行通知。可能会添加支持更多功能的额外 URL，因此最好不要过度依赖这些现有 URL。

## 接受来自其他应用程序的调用

能够让您的应用程序打开其他应用程序非常有用；但是，允许您的应用程序被其他应用程序打开可以创造许多其他有用的情况。

