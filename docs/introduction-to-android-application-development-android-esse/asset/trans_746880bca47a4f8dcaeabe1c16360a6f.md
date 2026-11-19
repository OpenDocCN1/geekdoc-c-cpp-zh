

> **提示**
> 如果您面向运行 API Level 9（Android 2.3 及更高版本）的设备，使用 apply() 方法而非 commit() 方法将会受益。但是，如果您需要支持旧版 Android，则应继续使用 commit() 方法，或在调用最合适的方法之前在运行时进行检查。即使只写入一个偏好设置，使用 apply() 也能使操作更顺畅，因为对文件系统的任何调用都可能阻塞一段明显（因此不可接受）的时间。

## 响应偏好设置更改

您的应用可以通过实现监听器并使用 registerOnSharedPreferenceChangeListener() 和 unregisterOnSharedPreferenceChangeListener() 方法将其注册到特定的 SharedPreferences 对象，来监听并响应共享偏好设置的更改。此接口类只有一个回调，它会将更改的共享偏好设置对象以及更改的特定偏好设置键名传递给您的代码。

## 在文件系统中查找偏好设置数据

在内部，应用偏好设置存储为 XML 文件。您可以通过 Android Device Monitor 中的 File Explorer 访问偏好设置文件。这些文件在 Android 文件系统中的以下目录：

```
/data/data/<package name>/shared_prefs/<preferences filename>.xml
```

偏好设置文件名对于私有偏好设置是 Activity 类名，或者是您为共享偏好设置指定的特定名称。以下是带有一些简单值的偏好设置文件的 XML 文件内容示例：

```
<?xml version="1.0" encoding="utf-8" standalone="yes" ?>
<map>
    <string name="String_Pref">Test String</string>
    <int name="Int_Pref" value="-2147483648" />
    <float name="Float_Pref" value="-Infinity" />
    <long name="Long_Pref" value="9223372036854775807" />
    <boolean name="Boolean_Pref" value="false" />
</map>
```

了解应用偏好设置文件格式对于测试目的很有帮助。您可以使用 Android Device Monitor 在设备与计算机之间复制偏好设置文件。由于共享偏好设置只是一个文件，常规文件权限适用。在创建文件时，您指定文件的模式（权限）。这决定了文件是否可在现有包之外读取。

> **注意**
> 有关使用 Android Device Monitor 和 File Explorer 的更多信息，请参阅附录 C，“快速入门：Android Device Monitor。”

## 创建可管理的用户偏好设置

您现在了解如何以编程方式存储和检索共享偏好设置。这对于保持应用状态非常有效，但如果您有一组用户设置，并希望以简单、一致且符合平台标准的方式让用户编辑它们，该怎么办？好消息！您可以使用实用的 `PreferenceActivity` 类（`android.preference.PreferenceActivity`）轻松实现此目标。

> **提示**
> 本节中提供的许多代码示例均摘自 `SimpleUserPrefs` 应用程序。`SimpleUserPrefs` 应用程序的源代码可在本书网站上供下载。

实现基于 `PreferenceActivity` 的解决方案需要以下步骤：

- 1. 在偏好设置资源文件中定义偏好设置集。
- 2. 实现 `PreferenceFragment` 类并将其与偏好设置资源文件关联。请注意，`PreferenceFragment` 仅适用于 Android 3.0 及更高版本。为保持向后兼容性，如有需要，可以使用不带 `PreferenceFragment` 的 `PreferenceActivity` 来支持旧版平台版本。
- 3. 实现 `PreferenceActivity` 类并添加您刚刚创建的 `PreferenceFragment`。
- 4. 如常在应用中连接 `Activity`。例如，在清单文件中注册它，正常启动 `Activity` 等等。

现在让我们更详细地查看这些步骤。

### 创建偏好设置资源文件

首先，您创建一个 XML 资源文件来定义用户允许编辑的偏好设置。偏好设置资源文件包含根级别的 `<PreferenceScreen>` 标签，后跟各种偏好设置类型。这些偏好设置类型基于 Preference 类（`android.preference.Preference`）及其子类，例如 `CheckBoxPreference`、`EditTextPreference`、`ListPreference`、`MultiSelectListPreference` 等。有些偏好设置自 Android SDK 首次发布以来就已存在，而其他一些（例如 `MultiSelectListPreference` 类）是在 Android API Level 11 中引入的，且与旧设备不向后兼容。

每个偏好设置都应包含一些元数据，例如将显示给用户的标题和摘要文本。您还可以指定默认值，对于启动对话框的偏好设置，还可以指定 Dialog 提示。有关特定偏好设置类型关联的特定元数据，请参阅 Android SDK 文档中其子类的属性。以下是大多数偏好设置都应设置的常见 Preference 属性：

- android:key 属性用于指定共享偏好设置的键名。
- android:title 属性用于指定偏好设置的友好名称（如编辑屏幕上所示）。
- android:summary 属性用于提供有关偏好设置的更多详细信息（如编辑屏幕上所示）。
- android:defaultValue 属性用于指定偏好设置的默认值。

与任何资源文件一样，偏好设置资源文件可以使用原始字符串或引用字符串资源。以下偏好设置资源文件示例两者都有（字符串数组资源在 strings.xml 资源文件的其他位置定义）：

```
<?xml version="1.0" encoding="utf-8"?>
<PreferenceScreen
    xmlns:android="http://schemas.android.com/apk/res/android">
<EditTextPreference
    android:key="username"
    android:title="Username"
    android:summary="This is your ACME Service username"
    android:defaultValue=""
    android:dialogTitle="Enter your ACME Service username." />
<EditTextPreference
    android:key="email"
    android:title="Configure Email"
    android:summary="Enter your email address"
    android:defaultValue="your@email.com" />
<PreferenceCategory
    android:title="Game Settings">
<CheckBoxPreference
    android:key="bSoundOn"
    android:title="Enable Sound"
    android:summary="Turn sound on and off in the game"
    android:defaultValue="true" />
<CheckBoxPreference
    android:key="allowCheats"
    android:title="Enable Cheating"
    android:summary="Turn the ability to cheat on and off in the game"
    android:defaultValue="false" />
</PreferenceCategory>
<PreferenceCategory
    android:title="Game Character Settings">
<ListPreference
    android:key="gender"
    android:title="Game Character Gender"
    android:summary="This is the gender of your game character"
    android:entries="@array/char_gender_types"
    android:entryValues="@array/char_genders"
    android:dialogTitle="Choose a gender for your character:" />
<ListPreference
    android:key="race"
    android:title="Game Character Race"
    android:summary="This is the race of your game character"
    android:entries="@array/char_race_types"
    android:entryValues="@array/char_races"
    android:dialogTitle="Choose a race for your character:" />
</PreferenceCategory>
</PreferenceScreen>
```

此 XML 偏好设置文件分为两个类别，并定义了用于收集多个信息的字段，包括用户名（String）、声音设置（boolean）、作弊设置（boolean）、角色性别（固定 String）和角色种族（固定 String）。

例如，此示例使用 CheckBoxPreference 类型来管理布尔型共享偏好设置值，例如游戏设置（如是否启用声音或是否允许作弊）。布尔值可直接从屏幕上勾选或取消勾选。该示例使用 EditTextPreference 类型来管理用户名，并使用 ListPreference 类型让用户从选项列表中进行选择。最后，设置使用 <PreferenceCategory> 标签组织成类别。

