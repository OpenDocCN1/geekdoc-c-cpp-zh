

## 下载和配置 Eclipse ADT 插件

安装 Android SDK 后，您需要 ADT 插件。它的作用是添加创建 Android 项目（和 Android 测试项目）所需的功能，因为这些功能未包含在基础 Eclipse 安装中。此外，该插件向 Eclipse 添加了调试工具，以帮助 Android 开发过程。图 6-4 显示了安装 ADT 插件的界面。升级 ADT 时也会使用此界面。当发布新版本的 Android OS 时，工具通常会进行修订。

![](img/a2ee65fa12dec630c30eee1873b57f84_184_0.png)

图 6-4: 安装 ADT 插件

使用 Eclipse 安装的更新管理器功能，在开发计算机上安装 ADT 的最新修订版。请执行以下步骤：

- 1. 启动 Eclipse 并选择 Help > Install New Software。
- 2. 单击右上角的 Add。
- 3. 在出现的 Add Repository 对话框中，为名称输入 ADT plug-in，为位置输入以下 URL：https://dl-ssl.google.com/android/eclipse/。
- 4. 单击 OK。如果获取插件时遇到问题，请尝试在位置 URL 中使用“http”而不是“https”（出于安全考虑，更倾向于使用“https”）。
- 5. 在 Available Software 对话框中，选择 Developer Tools 旁边的复选框，然后单击 Next。
- 6. 下一个窗口显示要下载的工具列表。单击 Next。
- 7. 阅读并接受许可协议，然后单击 Finish。如果收到安全警告，指出无法建立软件的真实性或有效性，请单击 OK。
- 8. 安装完成后，重新启动 Eclipse。

下载 ADT 插件后，需要将其配置为与之前下载的 Android SDK 通信。这样 Eclipse 就可以构建、运行和调试 Android 应用程序，而无需打开终端或命令行。图 6-5 显示了需要在 Eclipse 首选项中添加 Android SDK 链接的位置。

成功下载 ADT 后，下一步是在 Eclipse 中修改 ADT 首选项，使其指向 Android SDK 目录（参见图 6-5）：

- 1. 选择 Window ➤ Preferences 打开首选项面板。在 Mac OS X 中，单击 Eclipse ➤ Preferences。
- 2. 在左侧面板中选择 Android。
- 3. 您可能会看到一个对话框，询问是否要向 Google 发送使用统计信息。如果是，请做出选择并单击 Proceed。在单击 Proceed 之前，您无法继续此过程。
- 4. 在主面板的 SDK Location 中，单击 Browse 并找到下载的 SDK 目录。
- 5. 单击 Apply，然后单击 OK。

![](img/a2ee65fa12dec630c30eee1873b57f84_185_0.png)

图 6-5: ADT 配置屏幕

## 安装其他 SDK 组件

准备 Android 开发环境的最后一步是下载其他 Android OS 包。这使您可以构建针对该 OS 的应用程序，并为您提供模拟运行该 OS 的设备所需的工具，以便测试您的所有应用程序，无论它们是否针对该 OS 版本。图 6-6 显示了在针对 Android OS 版本时您有多少选项。

![](img/a2ee65fa12dec630c30eee1873b57f84_186_0.png)

图 6-6: 使用 SDK 管理器

正确配置和使用此工具将确保您拥有所有最新的 SDK 和实用程序。请注意，您不一定需要图 6-6 中列出的所有 SDK 版本；这只是为了说明您的选择范围。

在 Eclipse 中加载 Android SDK 管理器只需几个步骤：

- 1. 打开 Eclipse。
- 2. 选择 Window ➤ Android SDK and AVD Manager。
- 3. 在左侧面板中选择 Available Packages。这将显示当前可从 SDK 存储库下载的所有组件。
- 4. 选择要安装的组件，然后单击 Install Selected。
- 5. 验证并接受您想要的组件（确保每个组件都带有绿色复选标记），然后单击 Install。组件将现在安装到现有的 Android SDK 目录中。

> 我建议您下载并安装 Android 2.2.x、Android 2.3.x 和 Android 3.x 版本。这将为您提供最新的两个手机特定版本的 Android，以及当前的平板电脑版本的 Android。由于 Android 4.0 非常新，您可以选择获取它，但请理解，您可能需要购买更新的设备来测试针对该版本的应用。

## 开发

以下部分讨论应用程序布局和 Android 应用开发。

## 创建新项目

首先——您想要创建一个新的 Android 项目。图 6-7 中高亮显示的行是您想要的项目类型。

![](img/a2ee65fa12dec630c30eee1873b57f84_187_0.png)

图 6-7: 创建新的 Android 项目

首先，您需要为应用程序命名并将其添加到工作区。可以将工作区视为应用程序所在的文件夹。图 6-8 说明了新建 Android 项目屏幕的外观。

为应用程序命名后，您需要为其指定包名，设置运行应用程序所需的最低 SDK，并命名应用程序运行时将运行的初始 Activity。如果要向工作区添加测试项目，可以在此步骤中执行。图 6-9 显示了新建项目向导中已完成的应用程序信息步骤。

此时有一个重要提示：请确保您的包名是唯一的。包名的标准格式是 com.companyName.applicationName。这必须是唯一的，因为这是 Android 设备和 Android 市场上识别它的方式。进行更新时，只能在您的包名范围内进行。如果更改包名，版本之间将没有升级路径。

通常，当您利用核心 Android 版本发布时不存在的权限或功能，或者想要针对特定类型的设备（平板电脑与手机）时，会设置所需的最低 SDK。主要的跨越发生在 1.6 和 2.1 之间、2.3 和 3.x 之间，以及 3.x 和 4.x 之间。图 6-10 显示了您已安装并可在创建应用程序时针对的所有 SDK。请注意，此屏幕上充满 SDK 的原因是因为我花时间全部下载它们以供演示。

![](img/a2ee65fa12dec630c30eee1873b57f84_188_0.png)

图 6-8: 为项目命名

![](img/a2ee65fa12dec630c30eee1873b57f84_188_1.png)

图 6-9: 配置应用程序信息

![](img/a2ee65fa12dec630c30eee1873b57f84_189_0.png)

图 6-10: 为您的应用选择 SDK 版本

在构建应用程序时，此文本也非常重要。您设置的最低 SDK 版本指定了应用程序将运行的最低可能 SDK 版本，也是应用程序将运行的主要版本。Android 1.5 是仍受支持的最低 SDK 版本，Android 4.0.3（撰写本文时）是最高版本。

> 图 6-10 显示了我机器上安装的所有 SDK 版本旁边的 Google 版本 SDK。Google API 为每个 API 级别添加了其他功能。在决定是否使用 Google API 时，请自行判断，并在需要它们提供的功能时进行研究。

## 项目结构

图 6-11 中需要注意的主要部分是 `src` 和 `res` 文件夹以及 `AndroidManifest.xml` 文件。它显示了我之前步骤中构建的应用程序的项目布局。

您的所有代码都位于 src 文件夹中，位于您的 Package Namespace 下。res 文件夹保存不同硬件规格的布局和资源。HDPI、LDPI 和 MDPI 是您可以创建图像的分辨率。layout 子文件夹保存所有 XML 布局。这些是您的应用程序呈现的方式。代码将用于填充这些布局。所有 XML 布局都存储在 res 的 layout 子文件夹中，您的代码将在项目视图的 src 文件夹的命名空间下链接。

![](img/a2ee65fa12dec630c30eee1873b57f84_190_0.png)

图 6-11: 基本项目结构

Android 清单是您应用程序的核心。它保存了应用程序的完整配置（图 6-12）——您请求的权限（图 6-14）、应用程序属性（图 6-13）以及要附加到应用程序的插桩链接。您可以在 Eclipse 的清单编辑器或 XML（图 6-15）中编辑它，因为它是以这种方式保存的。

![](img/a2ee65fa12dec630c30eee1873b57f84_190_1.png)

图 6-12: 主清单编辑器

