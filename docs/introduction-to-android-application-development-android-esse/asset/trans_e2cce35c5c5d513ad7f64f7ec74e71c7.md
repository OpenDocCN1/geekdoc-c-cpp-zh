

## 注意

请确保您的计算机上正在运行模拟器，或者已将真实设备连接到计算机，以便在该设备上运行测试。如果计算机上连接了多个设备或模拟器，您可能会看到一个选择界面，用于选择要在其上运行测试的设备。

测试应开始运行，您必须等待测试完成，以确定测试是通过还是失败。

## 分析测试结果

测试完成后，您应该会在 Android Studio 中看到“运行”选项卡打开。如果您的测试编写正确，您应该会看到图 21.8 所示的结果，表明测试已通过。

请注意，图 21.8 中运行了 testPreConditions() 方法。图标提供了测试运行成功完成的视觉指示。还要注意完成 testPreConditions() 方法所花费的时间。

![](img/931f28a06e14c31e8292242490ebd567_527_0.png)

图 21.8 Android Studio 显示 testPreConditions() 方法已通过。

![](img/931f28a06e14c31e8292242490ebd567_528_0.png)

图 21.9 Android Studio 显示 testPreConditions() 方法测试失败。

测试失败意味着预期结果与实际结果不匹配。图标会告知您测试已失败。如果测试失败，您将看到类似于图 21.9 所示的窗口。

## 添加更多测试

测试项目包含一些其他测试，但由于它们非常相似，此处我们只介绍其中一个测试。有关提供所有测试方法的完整代码清单，请参阅 PasswordMatcherTest 类。我们将讨论的测试是 testMatchingPasswords() 方法。正如方法名称所暗示的那样，此测试将确定我们提供给应用程序的密码是否匹配，如果匹配，则会告知我们测试的预期视觉结果是否与应用程序在提供匹配密码输入时实际输出的内容一致。

以下是我们的 testMatchingPasswords() 方法：

```
public void testMatchingPasswords() {
TouchUtils.clickView(this, password);
sendKeyEvent(GOOD_PASSWORD);
TouchUtils.clickView(this, matchingPassword);
sendKeys(GOOD_PASSWORD);
TouchUtils.clickView(this, button);
String p = password.getEditText().toString();
assertEquals("abc123", p);
String mp = matchingPassword.getEditText().toString();
assertEquals("abc123", mp);
assertEquals(p, mp);
int visibility = passwordResult.getVisibility();
assertEquals(View.VISIBLE, visibility);
String notice = passwordResult.getNotice().toString();
assertEquals(passwordMatcherActivity.getResources()
        .getString(R.string.passwords_match_notice), notice);
int textColor = passwordResult.getCurrentTextColor();
assertEquals(passwordMatcherActivity.getResources()
        .getColor(R.color.green), noticeColor);
}
```

此测试执行几项操作。由于我们已在 setUp() 方法中初始化了视图，因此可以开始测试我们的应用程序。我们首先调用 TouchUtils.clickView() 方法来启动该方法。TouchUtils 类提供用于在应用程序中模拟触摸事件的方法。在 password EditText 字段上调用 clickView() 方法会获取字段的焦点，并允许测试使用 sendKeys() 方法将 GOOD_PASSWORD 值输入到 EditText 字段中。我们继续测试，获取 matchingPassword EditText 字段的焦点，并使用 sendKeys() 方法让测试将相同的 GOOD_PASSWORD 值输入到第二个 EditText 字段中。然后，我们使用 getText() 方法获取每个 EditText 值的文本值，以确保这些值等于测试输入的 GOOD_PASSWORD 值，然后检查两个 EditText 值是否相互等于。接着，测试会检查 passwordResult TextView，查看其可见性是否已设置为 View.VISIBLE，并进一步检查文本值是否确实是我们期望的值。最后，我们获取 passwordResult TextView 的文本颜色值，并检查该值是否等于绿色。

运行测试时，您应该会看到 PasswordMatcher activity 启动，并且还会注意到两个 EditText 值会自动开始在各自的字段中接收密码输入，随后名为“Match Passwords”的按钮接收点击。按钮接收测试点击后，您最终应该会看到 `TextView` 显示为可见，并且 `PasswordMatcherActivity` 应该会显示一条绿色成功通知，内容为“Passwords match!”（参见图 21.10）。

运行测试后，我们应该会看到测试通过，这意味着应用程序响应符合预期（参见图 21.11）。

以下是 android.test 包中您可能需要了解的几个类。有关带有描述的完整列表，请参阅此处的 Android 文档：http://d.android.com/reference/android/test/package-summary.html

- ActivityInstrumentationTestCase2<?>: 用于对单个 Activity 进行功能测试
- MoreAsserts: 用于提供特定于 Android 的其他断言方法
- TouchUtils: 用于执行触摸事件
- ViewAsserts: 用于提供用于对视图进行断言的断言方法

![](img/931f28a06e14c31e8292242490ebd567_530_0.png)

图 21.10 PasswordMatcher 应用程序显示一个绿色的 TextView，指示输入的密码匹配。

![](img/931f28a06e14c31e8292242490ebd567_531_0.png)

图 21.11 Android Studio 显示成功的测试运行。

## 更多 Android 自动化测试程序和 API

自动化测试是开发 Android 应用程序时应使用的非常强大的工具。Android 版 JUnit 只是 Android SDK 提供的自动化测试工具之一。Android SDK 还提供其他用于测试应用程序的工具，并提供了测试支持库。以下是可用于测试应用程序的一些工具：

- **UI/应用程序猴子测试工具（Monkey）：** 此程序名为 monkey，可以使用 adb shell 命令从命令行运行。使用此工具对应用程序进行压力测试，它会在应用程序运行时生成并向测试设备发送随机事件。这对于发现当向应用程序抛出随机事件时可能存在的 bug 非常有用。
- **monkeyrunner：** 这是一个用于编写 Python 程序的测试 API，用于控制自动化测试过程。monkeyrunner 程序在 Android 模拟器或设备之外运行，可用于运行单元测试、安装和卸载 .apk 文件、跨多个设备进行测试、在运行测试周期期间拍摄应用程序屏幕截图，并提供更多有用功能。
- **AndroidJUnitRunner：** 这是一个与 JUnit 3 或 JUnit 4 兼容的测试运行器，用作 InstrumentationTestRunner 类的替代品，后者仅与 JUnit 3 兼容，并包含在测试支持库中。
- **Espresso：** 这是一个 UI 测试框架，用于在单个应用程序内测试应用程序用户流，并与 AndroidJUnitRunner 配合使用；它也包含在测试支持库中。
- **uiautomator：** 这是一个在 API 级别 16 中添加的测试框架和命令行工具。uiautomator 工具用于使用 adb shell 命令从命令行运行测试。您可以使用此工具在一个或多个设备上自动化用户界面测试，并自动化用户界面的功能测试。
- **UiAutomator：** 这是一个用于模拟用户事件并利用 AccessibilityService API 在自动化测试期间检查用户界面的测试类。您可以使用此类模拟跨多个应用程序的用户事件，并且它包含在测试支持库中。

## 总结

在本章中，我们为您——应用程序质量的守护者——提供了测试 Android 应用程序的实用知识，并介绍了如何使用单元测试测试 Android 应用程序的实际示例。

无论您是一个人还是一百人的团队，测试应用程序对项目成功都至关重要。幸运的是，Android SDK 提供了多种用于测试应用程序的工具，以及一个强大的单元测试框架和其他复杂的测试 API。通过遵循标准 QA 技术并利用这些工具，您可以确保交付给用户的应用程序尽可能完美。

## 测验问题

- 1. 判断题：移动应用程序常见的典型缺陷之一是应用程序占用设备过多磁盘空间。
- 2. 列出任何 QA 团队都应考虑的三种专业测试场景。
- 3. 用于测试 Android 应用程序的单元测试库的名称是什么？
- 4. 使用 JUnit 3 测试 Android 应用程序时，测试方法必须以什么前缀开头？
- 5. 判断题：测试应用程序的默认起始值是多余的。
- 6. 哪个 Android 测试类用于在单元测试中执行触摸事件？

