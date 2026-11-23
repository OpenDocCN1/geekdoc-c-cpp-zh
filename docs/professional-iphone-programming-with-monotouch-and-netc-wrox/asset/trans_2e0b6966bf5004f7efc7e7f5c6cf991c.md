

## The .zip Method

如果你选择了 .zip 方法，你需要向测试者发送以下内容：压缩在 .zip 文件中的 YourApp.app，以及文件 YourApp_AdHoc_Provisioning_Profile.mobileprovision。

我通常通过电子邮件将这两个文件发送给测试者。但是请注意，某些电子邮件提供商可能不允许你发送 AppName.zip，因为它包含二进制文件。如果是这种情况，请将文件上传到 FTP 服务器，并向测试者发送链接。安装 Ad-Hoc 构建版本与安装普通 iPhone 应用类似。

- 1. 如果你在电子邮件中有 .zip 和 .mobileprovision 文件，请将它们保存到方便的位置，例如桌面。
- 2. 将 .mobileprovision 文件拖放到 iTunes 中的 Library > Applications。在 Mac 上，你可以直接将其拖到程序坞中的 iTunes 图标（图 15-5 显示了 Windows 下的情况）。
- 3. 提取 .zip 文件。为此，右键单击 .zip 文件并选择 Extract All...（参见图 15-6）。逐步完成向导，通过单击 Next 接受默认值。Windows Vista 用户：内置的 Extract All... 命令会损坏应用程序，使其无法安装。你应该尝试使用其他 zip 程序（如 WinZip 或 WinRar）来提取 zip 文件。
- 4. 找到 .app 文件夹（通常是 AppName.app）（参见图 15-7）。

![](img/8b5a616556444d23bb432b7d662a9d57_356_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_356_1.png)

![](img/8b5a616556444d23bb432b7d662a9d57_356_2.png)

- 5. 将整个 .app 文件夹拖放到 iTunes 中的 Library > Applications。在 Mac 上，你可以直接将其拖到程序坞中的 iTunes 图标（参见图 15-5）。
- 6. 验证应用程序是否出现在 Library > Applications 中。请注意，它不会显示其正常图标（参见图 15-8）。

![](img/8b5a616556444d23bb432b7d662a9d57_357_0.png)

图 15-8

- 7. 在 iTunes 中，在 Devices 下选择你的设备，选择 Application 选项卡，并确保新应用程序已勾选（参见图 15-9）。

![](img/8b5a616556444d23bb432b7d662a9d57_357_1.png)

图 15-9

- 8. 现在像平常一样同步你的 iPhone/iPod Touch。同步完成后，新的 Ad-Hoc 应用将作为设备上的常规应用程序出现。

## The .ipa Method

要创建 .ipa，将你的 AppName.app 目录移动到名为 Payload 的新目录中，然后压缩 Payload 文件夹并将文件扩展名更改为 .ipa。

- 1. 如果你在电子邮件中有 .ipa 和 .mobileprovision 文件，请将它们保存到方便的位置，例如桌面。
- 2. 将 .ipa 和 .mobileprovision 文件拖放到 iTunes 中的 Library > Applications（参见图 15-5）。在 Mac 上，你可以直接将它们拖到程序坞中的 iTunes 图标。
- 3. 验证应用程序是否出现在 Library > Applications 中。请注意，它不会显示其正常图标（参见图 15-8）。
- 4. 在 iTunes 中，在 Devices 下选择你的设备，选择 Application 选项卡，并确保新应用程序已勾选（参见图 15-9）。
- 5. 同步你的设备并试用新应用！

## PREPPING FOR SUBMISSION

在你能将付费应用发布到 App Store 之前，必须采取几个步骤。首先，你必须同意所有付费应用合同，并提交你的税务和银行路由信息。为了获得最佳效果，你应该在开始开发应用之前就完成这些操作。这些合同有一个必须经过的审批流程，有时需要几周时间才能获得 Apple 的批准。

### Building a Distribution Version of Your App

MonoTouch 团队在使 MonoDevelop 中构建分发版本的过程与 Xcode 中的过程紧密模仿方面做得非常出色，以便你可以遵循 Apple 关于构建分发版本的说明。

> 请注意，你也可以使用 Run > Debug in Xcode 命令将项目导出到 Xcode，并遵循 Xcode 中关于分发代码签名的 Apple 说明。

### Adding a New Configuration for Distribution

在你可以制作分发构建版本之前，需要为 MonoDevelop 添加一个用于分发的新配置。你必须为解决方案和解决方案中的每个项目执行此操作。

从菜单中选择 Project > Solution Options，你将看到 Solution Options 对话框。

选择 Configurations 面板并单击 Add 按钮。在 New Configuration 对话框中为配置选择一个名称，例如 Distribution，并确保 Platform 字段设置为 iPhone。

> 再次提醒，为了省去为解决方案中的每个项目执行此操作的步骤，只需勾选 Create configurations for all solution items 复选框。

与你的解决方案一样，你将选择 Configurations 面板并单击 Add 按钮。在 New Configuration 对话框中使用与解决方案中相同的配置名称，例如 Distribution，并确保 Platform 字段设置为 iPhone，就像在解决方案中一样。

### Changing the Signing Options for the Configuration

在 Project Options 对话框中，选择 iPhone Bundle Signing 面板，并使用面板顶部的下拉菜单，选择你希望编辑签名设置的配置。这应该是你在上一步中创建的配置，在此例中为 _Distribution_。

为你的应用程序选择签名身份。这应该是你在创建分发证书时从 Apple 的 iPhone Developer 门户获得的分发身份。如果你希望 MonoDevelop 自动选择正确的身份，请选择 Distribution (Automatic)。

选择你为应用程序创建的分发配置文件，该配置文件是你从 Apple 的 iPhone Developer 门户获得的。MonoDevelop 只列出与你选择的身份关联的配置文件。

### Reviewing Bundle Settings

在实际构建应用程序之前，你需要审查包设置以确保它们对该应用程序是正确的。为此，选择 iPhone Application 窗格。在此过程中，确保你已设置显示名称和版本号，并且包标识符与配置文件中的包标识符匹配。你还需要在此屏幕上指定你的 57x57 应用程序图标。

### Building the Project

完成上述步骤后，你现在可以继续制作分发构建版本。在 MonoDevelop 中启动构建过程之前，将活动构建配置切换到你之前设置的新配置文件（_Distribution_）。

然后构建项目。你可以通过进入项目文件夹 /bin 来找到构建包。你需要提交给 Apple 的全部内容是压缩在 .zip 文件中的应用程序。

> > 再次提醒，应用程序可能不在 /bin 文件夹中：它将位于你在项目选项的 Output 窗格中决定放置的任何位置。

### Presubmission Checklist

以下清单涵盖了在提交应用程序之前需要处理的基本步骤。

- 1. 完成所有 Ad-Hoc 测试。
- 2. 在 Xcode 应用程序中，这是你需要确保更新应用程序中的 `Info.plist` 文件的地方。幸运的是，MonoDevelop 为你处理了所有这些，使用你在 Application Bundle 和 Application Signing 窗格中填写的信息。
- 3. 设置包标识符（如果你尚未设置）为 YourAppName。标识符不应包含空格或特殊字符 — 字母数字字符和连字符是可以的。
- 4. 如果你希望应用程序在实际设备上的名称与其在 MonoDevelop 中的名称不同，请也更改 Bundle Display Name。
- 5. 更新包版本。如果这是你第一次提交此应用程序，版本号可能应该是 1.0。
- 6. 确保已设置图标文件（这应该是一个 57x57 .png 文件）。
- 7. 为你的应用程序为 App Store 编写描述。应用程序上传页面说描述应该是 700 个字符或更少，但该限制似乎没有强制执行。
- 8. 为你的应用程序选择一个数字 SKU。这不能留空，并且必须是每个应用程序的唯一数字。（我通常使用 YYMM，例如 0902，但你可以使用任何你想要的数字，只要它是数字。）
- 9. 准备你的屏幕截图。你至少需要一个主屏幕截图，以及最多四个次要屏幕截图。确保它们的尺寸正确（竖屏为 320x480，横屏为 320x460）。
- 10. 准备你的 iTunes 艺术作品。这是一个 512x512 像素、72dpi 的 JPEG。它应该尽可能与你的图标艺术作品匹配 — 如果这两张图片不相似，应用程序有时会被拒绝。

## Submitting via iTunes Connect

现在你已经完成了提交前清单并处理了所有这些事项，你已准备好通过 iTunes Connect 提交应用程序。当你登录 developer.apple.com/iphone 时，右侧有一个指向 iTunes Connect 的链接。登录到 iTunes Connect 后，单击 Manage Your Applications，然后单击 Add New Application。

应用程序信息页面要求你提供应用程序名称、描述、版权信息、版本号、SKU、应用程序 URL 和支持 URL，以及支持电子邮件地址（所有这些都是必填项）。你输入的 URL 转换如下：

| ITUNES CONNECT 称其为： | 在你的应用程序 iTunes 页面上显示的内容： |
|---|---|
| Application URL | 公司名称网站 |
| Support URL | Appname 支持 |

如果这是你第一次将应用程序上传到 App Store，并且你以个人开发者身份注册，你将被问及是否要设置公司名称。请仔细考虑这一点 — 一旦设置，你将无法在不致电 Apple 并经过其电话支持线路的情况下更改它。如果你设置了公司名称，你的所有应用程序都将显示它。

应用程序上传页面是你上传内容的地方：你的应用程序（编译后的二进制文件的 .zip 文件）、iTunes 艺术作品 JPG，以及你的主屏幕截图和次要屏幕截图。上传次要屏幕截图时，你应该按照你希望它们在 App Store 中出现顺序的相反顺序上传。例如，如果你有名为 ss1.jpg、ss2.jpg、ss3.jpg 和 ss4.jpg 的屏幕截图，你将把 ss1.jpg 作为主屏幕截图，然后逐个添加 ss4.jpg、ss3.jpg 和 ss2.jpg 到次要屏幕截图字段。

