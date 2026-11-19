

接下来，你需要设置好你的 PreferenceActivity 类，并告知它你的偏好设置资源文件。

## 使用 PreferenceActivity 类

PreferenceActivity 类（android.preference.PreferenceActivity）是一个辅助类，能够显示 PreferenceFragment。这个 PreferenceFragment 加载你的 XML 偏好设置资源文件，并将其转换为标准设置界面，类似于你在 Android 设备设置中看到的界面。图 14.1 显示了前一节讨论的偏好设置资源文件加载到 PreferenceActivity 类后的屏幕外观。

要设置你的新偏好设置资源文件，请在应用程序中创建一个扩展 PreferenceActivity 类的新类。接下来，重写你类的 onCreate() 方法。获取 Activity 的 FragmentManager，启动一个 FragmentTransaction，将你的 PreferenceFragment 插入到 Activity 中，然后调用 commit()。使用 addPreferencesFromResource() 方法将偏好设置资源文件绑定到 PreferenceFragment 类。你还会想要获取 PreferenceManager（android.preference.PreferenceManager）的实例，并在此处设置这些偏好设置的名称，以便在应用程序的其余部分使用（如果你使用的名称不是默认名称）。以下是 SimpleUserPrefsActivity 类的完整实现，它封装了这些步骤：

![](img/931f28a06e14c31e8292242490ebd567_388_0.png)

图 14.1 使用 PreferenceActivity 管理的游戏设置。

```java
public class SimpleUserPrefsActivity extends PreferenceActivity {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        FragmentManager manager = getFragmentManager();
        FragmentTransaction transaction = manager.beginTransaction();
        transaction.replace(android.R.id.content,
                new SimpleUserPrefsFragment());
        transaction.commit();
    }
}
```

```java
public static class SimpleUserPrefsFragment extends PreferenceFragment {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        PreferenceManager manager = getPreferenceManager();
        manager.setSharedPreferencesName("user_prefs");
        addPreferencesFromResource(R.xml.userprefs);
    }
}
```

现在你可以像往常一样简单地设置 Activity。不要忘记在应用程序的 Android 清单文件中注册它。当你运行应用程序并启动 UserPrefsActivity 时，你应该会看到类似图 14.1 的屏幕。尝试编辑所有其他偏好设置将启动一个带有适当类型提示（EditText 或 Spinner 控件）的对话框，如图 14.2 和 14.3 所示。使用 EditTextPreference 类型来管理 String 共享偏好设置值，例如用户名，如图 14.2 所示。使用 ListPreference 类型来强制用户从选项列表中选择，如图 14.3 所示。

## 使用标头组织偏好设置

Preference 标头的概念是在 Android 3.0（API 级别 11）中添加的。标头功能允许你的应用程序显示一个选项列表，用于导航到设置子屏幕。使用标头功能的系统应用程序的一个非常好的示例是 Android 系统设置应用程序。在大屏幕设备上，左侧窗格显示设置列表项，并且根据选定的设置项，确定右侧窗格中显示哪些设置选项。有几个设置步骤可让你的应用程序准备好采用 Preference 标头功能：

- 1. 为每个设置集合创建单独的 PreferenceFragment 类。

![](img/931f28a06e14c31e8292242490ebd567_390_0.png)

图 14.2 编辑 EditText（String）偏好设置。

- 2. 在新的 XML 文件中使用 `<preference-headers>` 标记定义标头列表。
- 3. 创建一个新的 PreferenceActivity 类，该类调用方法 `onBuildHeaders()` 来加载标头资源文件。

> **提示**
> 本节提供的许多代码示例均摘自 UserPrefsHeaders 应用程序。UserPrefsHeaders 应用程序的源代码可在本书网站上下载。

以下是一个标头文件示例，它将设置分组为单独的标头条目：

```xml
<preference-headers xmlns:android="http://schemas.android.com/apk/res/android">
    <header
        android:fragment="com.introtoandroid.userprefs.UserPrefsHeadersActivity$UserNameFrag"
        android:title="Personal Settings"
        android:summary="Configure your personal settings" />
    <header
        android:fragment="com.introtoandroid.userprefs.UserPrefsHeadersActivity$GameSettingsFrag"
        android:title="Game Settings"
        android:summary="Configure your game settings" />
    <header
        android:fragment="com.introtoandroid.userprefs.UserPrefsHeadersActivity$CharSettingsFrag"
        android:title="Character Settings"
        android:summary="Configure your character settings" />
</preference-headers>
```

在此，我们在 `<preference-headers>` 节点中定义了一些 `<header>` 条目。每个 `<header>` 仅定义三个属性：android:fragment、android:title 和 android:summary。我们的新 UserPrefsHeadersActivity 类应如下所示：

```java
public class UserPrefsHeadersActivity extends PreferenceActivity {
    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
    }

    @Override
    public void onBuildHeaders(List<Header> target) {
        loadHeadersFromResource(R.xml.preference_headers, target);
    }

    @Override
    protected boolean isValidFragment(String fragmentName) {
        return UserNameFragment.class.getName().equals(fragmentName) ||
               GameSettingsFragment.class.getName().equals(fragmentName) ||
               CharacterSettingsFragment.class.getName().equals(fragmentName);
    }

    public static class UserNameFrag extends PreferenceFragment {
        @Override
        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            PreferenceManager manager = getPreferenceManager();
            manager.setSharedPreferencesName("user_prefs");
            addPreferencesFromResource(R.xml.personal_settings);
        }
    }

    public static class GameSettingsFrag extends PreferenceFragment {
        @Override
        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            PreferenceManager manager = getPreferenceManager();
            manager.setSharedPreferencesName("user_prefs");
            addPreferencesFromResource(R.xml.game_settings);
        }
    }

    public static class CharSettingsFrag extends PreferenceFragment {
        @Override
        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            PreferenceManager manager = getPreferenceManager();
            manager.setSharedPreferencesName("user_prefs");
            addPreferencesFromResource(R.xml.character_settings);
        }
    }
}
```

![](img/931f28a06e14c31e8292242490ebd567_391_0.png)

图 14.3 编辑 ListPreference（String 数组）偏好设置。

为了清晰起见，我们将仅显示其中一个 `<PreferenceScreen>` 文件：

```xml
<PreferenceScreen xmlns:android="http://schemas.android.com/apk/res/android">
    <PreferenceCategory
        android:title="Username and Email">
    <EditTextPreference
        android:key="username"
        android:title="Username"
        android:summary="This is your ACME Service username"
        android:defaultValue="username01"
        android:dialogTitle="Enter your ACME Service username: " />
    <EditTextPreference
        android:key="email"
        android:title="Configure Email"
        android:summary="Enter your email address"
        android:defaultValue="your@email.com" />
    </PreferenceCategory>
</PreferenceScreen>
```

现在我们已经实现了应用程序，可以看到设置在单窗格（见图 14.4）和双窗格屏幕（见图 14.5）上的显示差异。

