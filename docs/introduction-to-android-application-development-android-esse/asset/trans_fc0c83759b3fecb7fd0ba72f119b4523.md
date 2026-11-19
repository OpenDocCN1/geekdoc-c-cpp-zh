

创建 PasswordMatcherTest java 类的步骤如下：

- 1. 在 Android Studio 中，从“运行/调试配置”下拉菜单中选择“编辑配置...”选项（参见图 21.2）。
- 2. 在“运行/调试配置”窗口中，单击“添加新配置”图标（+）并选择“Android 测试”（参见图 21.3）。
- 3. 将出现一个新的“Android 测试”配置供编辑。提供一个 Name，例如 app tests，从下拉菜单中选择“app 模块”，并选择“目标设备”设置的“显示选择器对话框”选项（参见图 21.4）。
- 4. 单击“确定”按钮，您现在应该看到 app tests 配置已被选为“运行/调试配置”（参见图 21.5）。
- 5. 现在我们需要创建 PasswordMatcherTest 类。如果您在 Android Studio 的符号化 Android 视图（即默认项目视图）中工作，请右键单击 app/java/com.introtoandroid.passwordmatcher (androidTest) 目录，并选择“新建，Java 类”。如果您在 Android Studio 的传统 Project 视图中工作，请右键单击 app/src/androidTest/java/com.introtoandroid.passwordmatcher 目录并选择“新建，Java 类”。将出现“创建新类”对话框；然后输入 Name 为 PasswordMatcherTest（图 21.6）。单击“确定”创建 PasswordMatcherTest 类。

现在我们的测试类已创建，在图 21.7 中可以看到显示 PasswordMatcherTest 类的文件夹结构，可从符号化 Android 视图（左侧）和传统 Project 视图（右侧）查看。

让我们继续按照以下步骤准备类以编写测试代码：

- 1. 在 PasswordMatcherTest 文件中，导入 ActivityInstrumentationTestCase2 类。此类允许我们为 PasswordMatcherActivity 类编写功能测试。导入语句应如下所示：
- 2. 我们还必须使用 ActivityInstrumentationTestCase2 扩展 PasswordMatcherTest 类，并将 PasswordMatcherActivity 作为 ActivityInstrumentationTestCase2 类的类型提供。类应扩展为以下形式：

```
public class PasswordMatcherTest extends ActivityInstrumentationTestCase2<PasswordMatcherActivity> { }
```

- 3. 在编写任何测试代码之前，我们还需要做一项添加，即添加一个类构造函数。请将以下代码添加到您的类中：

```
public PasswordMatcherTest() {
 super(PasswordMatcherActivity.class);
}
```

我们现在准备好开始为这个项目编写测试了。

## 编写测试

编写测试时需要遵循几个标准步骤。首先，我们需要创建一个 setUp 方法，为测试类提供在测试中需要访问的任何信息。这是我们要访问 PasswordMatcherActivity 的地方，这将使我们能够在整个测试过程中访问可能需要的任何视图。除了导入可能需要的任何类之外，我们还必须创建一些用于访问视图的变量。以下是导入语句：

```
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
```

以下是我们在测试项目中需要访问的变量：

- TextView title;
- EditText password;
- EditText matchingPassword;
- Button button;
- TextView passwordResult;
- PasswordMatcherActivity passwordMatcherActivity;

以下是我们的 setUp() 方法：

```
protected void setUp() throws Exception {
 super.setUp();
 passwordMatcherActivity = getActivity();
 title = (TextView) passwordMatcherActivity.findViewById(R.id.title);
 password = (EditText) passwordMatcherActivity.findViewById(R.id.password);
 matchingPassword = (EditText) passwordMatcherActivity.findViewById(R.id.matchingPassword);
 button = (Button) passwordMatcherActivity.findViewById(R.id.matchButton);
 passwordResult = (TextView) passwordMatcherActivity.findViewById(R.id.passwordResult);
}
```

setUp() 方法使用 getActivity() 方法获取 PasswordMatcherActivity，以便我们可以开始使用 findViewById 方法访问我们的视图。

现在我们可以开始编写测试用例，以确保应用程序行为正确。我们应该从测试应用程序的初始状态开始，以确保起始状态正确。尽管初始状态始终相同，但了解应用程序按预期启动是个好主意，因为如果在应用程序开始改变状态时出现问题，我们已经验证了起始状态符合预期，从而排除了起始状态作为罪魁祸首的可能性。

> **提示** 使用 JUnit 3 进行 Android 测试时，所有测试用例方法都必须以单词 test 开头，例如 testPreConditions() 或 testMatchingPasswords()。在方法名前加上单词 test 可让 JUnit 3 知道该方法确实是测试方法，而不仅仅是标准方法。只有以单词 test 开头的方法才会作为测试用例运行。

应用程序在执行过程中状态会改变的元素是两个 EditText 元素和 TextView 结果通知。确保测试以正确的输入开始，使我们有信心实际测试方法将以正确的值开始。让我们先编写第一个测试用例，以确保应用程序的起始状态符合预期。

```
public void testPreConditions() {
String t = title.getText().toString();
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.matcher_password_title), t);
String p = password.getText().toString();
String pHint = password.getHint().toString();
int pInput = password.getInputType();
assertEquals(EMPTY_STRING, p);
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.password), pHint);
assertEquals(129, pInput);
String mp = matchingPassword.getText().toString();
String mpHint = matchingPassword.getHint().toString();
int mpInput = matchingPassword.getInputType();
assertEquals(EMPTY_STRING, mp);
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.matching_password), mpHint);
assertEquals(129, mpInput);
String b = button.getText().toString();
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.match_password_button), b);
int visibility = passwordResult.getVisibility();
assertEquals(View.GONE, visibility);
}
```

## Android 单元测试 API 和断言

在运行第一个测试之前，让我们花点时间介绍一下断言。如果您是单元测试的新手，可能还没有接触过 assert 方法。断言将应用程序应该创建的预期值（由您提供的预期值）与运行应用程序时测试接收到的实际值进行比较。

您可以使用许多标准 JUnit 断言方法，但也有许多 Android 特定的断言方法。

testPreConditions() 方法首先获取 id 为 title 的 TextView 的文本值。然后我们使用 assertEquals() 方法，传入测试期望的文本属性值和 getText() 方法实际提供的值。运行测试时，如果值相等，则表示测试的某个特定断言通过。我们继续获取两个 EditText 字段的文本值、提示值和 inputType，并使用 assertEquals() 方法确保预期值与实际值匹配。我们还获取 Button 的文本值并检查是否与预期值匹配。我们通过确保 passwordResult 通知的可见性未显示且等于 View.GONE 值来结束该方法。

如果所有断言都通过，这意味着整个测试应该通过，并且应用程序的起始值就是它们应该具有的值。

## 使用 Android Studio 运行第一个测试

要使用 Android Studio 运行第一个测试，请在 Android Studio 中选择 app tests 配置（参见图 21.5），然后单击“运行”图标。

![](img/931f28a06e14c31e8292242490ebd567_521_0.png)

图 21.2 为创建测试配置而选择 Android Studio 的“编辑配置...”选项。

![](img/931f28a06e14c31e8292242490ebd567_522_0.png)

图 21.3 添加新的“Android 测试”配置。

![](img/931f28a06e14c31e8292242490ebd567_522_1.png)

图 21.4 配置 app tests 配置。

![](img/931f28a06e14c31e8292242490ebd567_523_0.png)

图 21.5 已选定 app tests 配置。

![](img/931f28a06e14c31e8292242490ebd567_523_1.png)

图 21.6 创建 PasswordMatcherTest 类。

![](img/931f28a06e14c31e8292242490ebd567_523_2.png)

图 21.7 从符号化 Android 视图（左侧）和传统 Project 视图（右侧）查看测试项目目录结构。

