

- `src/main/res/values/strings.xml`—MyFirstAndroidAppActivity使用的字符串资源文件，用于定义可在整个应用程序中重复使用的字符串变量。
- `src/main/res/values/styles.xml`—MyFirstAndroidAppActivity使用的样式资源文件，用于定义应用程序主题。
- `src/main/res/values-w820dp/dimens.xml`—尺寸资源文件，用于覆盖res/values/dimens.xml，以定义横向模式下7英寸和10英寸平板电脑的尺寸。
- `proguard-rules.pro`—Android Studio和ProGuard使用的生成的构建文件。编辑此文件以配置发布构建的代码优化和混淆设置。
- `build.gradle`—用于自定义Gradle构建系统属性的文件。
- `app.iml`—IntelliJ IDEA的模块。
- `.gitignore`—用于定义Git应忽略哪些文件的文件。

作为Android Studio项目的一部分，许多其他文件也保存在磁盘上。但是，此列表中包含的文件和资源目录是您将定期使用的重要项目文件。

## 在模拟器中运行您的Android应用程序

现在可以使用以下步骤运行MyFirstAndroidApp项目：

- 已选择名为app的运行/调试配置（参见图3.15），单击工具栏上的运行图标（▶）。
- 现在系统提示您选择运行设备（参见图3.16）。您为上一个示例启动的默认模拟器应列为运行设备。如果它尚未运行，请选择启动模拟器，如果尚未选择，则选择适当的AVD。然后单击确定。
- 如果尚未启动，Android模拟器将启动，这可能需要片刻时间。
- 如果模拟器已锁定，请解锁它。
- 应用程序启动，如图3.17所示。
- 在模拟器中单击返回按钮以结束应用程序，或单击主页以将其挂起。
- 单击收藏夹托盘中找到的所有应用按钮（参见图3.18），以从所有应用屏幕浏览所有已安装的应用程序。
- 您的屏幕现在应该类似于图3.19。单击我的第一个Android应用图标以再次启动应用程序。

![](img/931f28a06e14c31e8292242490ebd567_99_0.png)

图3.15 已选中名为app的运行/调试配置。

![](img/931f28a06e14c31e8292242490ebd567_100_0.png)

图3.16 选择先前启动的运行模拟器。

![](img/931f28a06e14c31e8292242490ebd567_100_1.png)

图3.17 我的第一个Android应用在模拟器中运行。

![](img/931f28a06e14c31e8292242490ebd567_101_0.png)

图3.18 所有应用按钮。

![](img/931f28a06e14c31e8292242490ebd567_101_1.png)

图3.19 我的第一个Android应用图标显示在所有应用屏幕上。

## 在模拟器中调试您的Android应用程序

在继续之前，您需要熟悉在模拟器中进行调试。为了说明一些有用的调试工具，让我们在我的第一个Android应用中制造一个错误。

在您的项目中，编辑名为MyFirstAndroidAppActivity.java的源文件。在您的类中创建一个名为forceError()的新方法，并在Activity类的onCreate()方法中调用此方法。forceError()方法会在您的应用程序中强制引发一个未处理的错误。

forceError()方法应该类似于这样：

```
public void forceError() {
    if(true) {
        throw new Error("Whoops");
    }
}
```

此时，运行（⌘）应用程序并观察发生的情况可能很有帮助。在模拟器中，您会看到应用程序意外停止。系统会显示一个对话框通知您应用程序已停止，如图3.20所示。关闭应用程序但保持模拟器运行。现在是调试的时候了。您可以使用以下步骤调试MyFirstAndroidApp应用程序：

- 已选择名为app的运行/调试配置（参见图3.15），单击工具栏上的调试图标（🐛）。
- 与启动运行配置时一样继续操作，并选择适当的模拟器，如果需要则将其解锁。

调试器附加可能需要片刻时间。如果这是您第一次调试Android应用程序，您可能需要在首次将应用程序附加到调试器时通过一些对话框，例如图3.21所示的对话框。

在Android Studio中，使用调试器选项卡（参见图3.22）查看断点、单步执行代码并查看有关应用程序的Logcat日志信息。这次，当应用程序失败时，您可以使用调试器确定原因。如果您允许应用程序在抛出异常后继续，您可以在Android Studio的调试器中查看结果。如果您检查调试器选项卡，您会看到您的应用程序因未处理的异常而被强制退出。

具体来说，有一个uncaughtException()错误，为java.lang.Error: Whoops。回到模拟器中，单击强制关闭按钮。现在，通过单击代码行左侧列内部来在forceError()方法以throw开头的行上设置断点，以便出现红色圆圈（参见图3.22）。

> 提示
> 
> 在Android Studio中，您可以通过单击代码行左侧列来设置断点，以便出现红色圆圈，或者您可以使用键盘快捷键切换断点——Windows上为Ctrl+F8，Mac上为Command+F8。您还可以使用Step Into (F7)、Step Over (F8)或Step Out (Shift+F8)单步执行代码。

在模拟器中，重新启动您的应用程序并单步执行代码。您会看到您的应用程序已抛出异常，然后异常会出现在调试器中。展开异常变量的内容会显示它是“Whoops”错误。这是反复崩溃您的应用程序并熟悉控件的好时机。

![](img/931f28a06e14c31e8292242490ebd567_103_0.png)

图3.20 我的第一个Android应用优雅地崩溃。

![](img/931f28a06e14c31e8292242490ebd567_103_1.png)

图3.21 等待调试器附加到模拟器。

![](img/931f28a06e14c31e8292242490ebd567_104_0.png)

图3.22 在Android Studio中调试MyFirstAndroidApp。

## 为您的Android应用程序添加日志支持

在开始深入了解Android SDK的各种功能之前，您应该熟悉日志记录，这是调试和学习Android的宝贵资源。Android日志功能位于android.util包的Log类中。有关android.util.Log类中一些有用方法，请参见表3.1。

要为MyFirstAndroidApp添加日志支持，请编辑文件MyFirstAndroidApp.java。首先，您必须为Log类添加适当的导入语句：

```
import android.util.Log;
```

### 表3.1 常用日志记录方法

| 方法 | 用途 |
| :--- | :--- |
| Log.e() | 记录错误 |
| Log.w() | 记录警告 |
| Log.i() | 记录信息性消息 |
| Log.d() | 记录调试消息 |
| Log.v() | 记录详细消息 |

### 提示

为了在Android Studio中节省时间，您可以使用代码中的类，并通过将鼠标悬停在类名上并按Alt+Enter来添加所需的导入。这将自动导入所需的包。如果出现命名冲突（这在Log类中经常发生），您可以选择打算使用的包。您还可以使用优化导入命令（Windows上为Ctrl+Alt+O，Mac上为Command+Option+O）让Android Studio自动组织您的导入。这将删除任何未使用的导入。

接下来，在MyFirstAndroidApp类中，声明一个常量字符串，您将使用它来标记来自此类的所有日志消息。您可以使用Android Studio中的Logcat实用程序将日志消息过滤到此DEBUG_TAG字符串：

```
private static final String DEBUG_TAG = "MyFirstAppLogging";
```

现在，在onCreate()方法中，您可以记录一些信息性内容：

```
Log.i(DEBUG_TAG, "In the onCreate() method of the MyFirstAndroidAppActivity Class");
```

在此过程中，您必须注释掉或删除之前的forceError()调用，以免应用程序失败。现在您已准备好运行MyFirstAndroidApp。保存您的工作并在模拟器中进行调试。请注意，您的日志消息会出现在Logcat列表中，DEBUG_TAG字段为MyFirstAppLogging（参见图3.23）。

![](img/931f28a06e14c31e8292242490ebd567_105_0.png)

