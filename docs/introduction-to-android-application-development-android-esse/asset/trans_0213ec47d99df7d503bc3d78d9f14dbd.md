

## 应用程序开发基础

- 14 使用 Android 首选项
- 15 访问文件和目录
- 16 使用 SQLite 保存
- 17 利用内容提供程序

## 使用 Android 首选项

应用程序关乎功能与数据。在本章中，我们将探讨在 Android 应用程序中持久化存储、管理和共享应用程序数据的最简单方式：即使用共享首选项。Android SDK 包含多种有用的 API，用于以不同方式存储和检索应用程序首选项。首选项以应用程序可用的键/值对组形式存储。共享首选项最适合以持久化方式存储简单类型的数据，例如应用程序状态和用户设置。

### 使用应用程序首选项

许多应用程序需要一种称为共享首选项的轻量级数据存储机制，用于存储应用程序状态、简单用户信息、配置选项及其他此类信息。Android SDK 提供了一个简单的首选项系统，用于在 Activity 级别存储原始应用程序数据，以及存储跨应用程序所有 Activity 共享的首选项。

> **提示**
> 本节中提供的许多代码示例均摘自 SimplePreferences 应用程序。SimplePreferences 应用程序的源代码可在本书网站（http://introtoandroid.blogspot.com）上下载。

### 确定何时适合使用首选项

应用程序首选项是一组持久化存储的数据值，这意味着首选项数据会在应用程序的生命周期事件中保留。换句话说，应用程序或设备可以启动和停止——开启和关闭——而不会丢失数据。

许多简单的数据值可以作为应用程序首选项存储。例如，您的应用程序可能希望存储应用程序用户的用户名。应用程序可以使用单个首选项来存储此信息，如下所示：

- 首选项的数据类型为 String。
- 存储值的键为名为 "UserName" 的 String。
- 数据的值为用户名 "HarperLee1926"。

### 存储不同类型的首选项值

首选项以键/值对组形式存储。以下数据类型受支持作为首选项设置值：

- 布尔值
- 浮点值
- 整数值
- 长整型值
- 字符串值
- 多个字符串值的集合

首选项功能位于 android.content 包的 SharedPreferences 接口中：要为应用程序添加首选项支持，必须执行以下步骤：

- 1. 检索 SharedPreferences 对象的实例。
- 2. 创建 SharedPreferences.Editor 以修改首选项内容。
- 3. 使用 Editor 对首选项进行更改。
- 4. 提交更改。

### 创建供单个 Activity 使用的私有首选项

单个 Activity 可以拥有自己的私有首选项，尽管它们仍由 SharedPreferences 类表示。这些首选项仅供特定 Activity 使用，不会与应用程序中的其他 Activity 共享。Activity 只能获取一组私有首选项，这些首选项仅以 Activity 类命名。以下代码从 Activity 内部检索 Activity 类的私有首选项：

```
import android.content.SharedPreferences;

...

SharedPreferences settingsActivity = getPreferences(MODE_PRIVATE);
```

您现在已检索到该特定 Activity 类的私有首选项。由于底层名称基于 Activity 类，对 Activity 类的任何更改都会更改读取的首选项。

### 创建供多个 Activity 使用的共享首选项

创建共享首选项类似。唯二的区别是我们必须为首选项集命名，并使用不同的调用来获取首选项实例，如下所示：

```
import android.content.SharedPreferences;
...
SharedPreferences settings =
getSharedPreferences("MyCustomSharedPreferences", MODE_PRIVATE);
```

您现在已检索到应用程序的共享首选项。您可以从应用程序中的任何 Activity 按名称访问这些共享首选项。您可以创建的不同共享首选项数量没有限制。例如，您可以拥有一些名为 "UserNetworkPreferences" 的共享首选项和其他名为 "AppDisplayPreferences" 的共享首选项。如何组织共享首选项由您决定。但是，您应将首选项名称声明为变量，以便在多个 Activity 中一致地重用该名称。以下是一个示例：

```
public static final String PREFERENCE_FILENAME = "AppPrefs";
```

### 搜索和读取首选项

读取首选项非常简单。只需检索要读取的 SharedPreferences 实例。您可以按名称检查首选项，检索强类型首选项，并注册以监听首选项的更改。表 14.1 描述了 SharedPreferences 接口中的一些有用方法。

| 方法 | 用途 |
|---|---|
| SharedPreferences.contains() | 检查特定名称的首选项是否存在 |
| SharedPreferences.edit() | 检索 Editor 以更改这些首选项 |
| SharedPreferences.getAll() | 检索所有首选项键/值对的映射 |
| SharedPreferences.getBoolean() | 按名称检索特定的布尔类型首选项 |
| SharedPreferences.getFloat() | 按名称检索特定的浮点类型首选项 |
| SharedPreferences.getInt() | 按名称检索特定的整数类型首选项 |
| SharedPreferences.getLong() | 按名称检索特定的长整型首选项 |
| SharedPreferences.getString() | 按名称检索特定的字符串类型首选项 |
| SharedPreferences.getStringSet() | 按名称检索特定的字符串集合首选项 |

### 添加、更新和删除首选项

要更改首选项，需要打开首选项编辑器，进行更改并提交。表 14.2 描述了 SharedPreferences.Editor 接口中的一些有用方法。

以下代码块检索 Activity 类的私有首选项，打开首选项编辑器，添加一个名为 SomeLong 的长整型首选项，并保存更改：

```
import android.content.SharedPreferences;
...
SharedPreferences settingsActivity = getPreferences(MODE_PRIVATE);
SharedPreferences.Editor prefEditor = settingsActivity.edit();
prefEditor.putLong("SomeLong", java.lang.Long.MIN_VALUE);
prefEditor.apply();
```

表 14.2 重要的 android.content.SharedPreferences.Editor 方法

| 方法 | 用途 |
| :--- | :--- |
| SharedPreferences.Editor.clear() | 删除所有首选项。此操作在任何 put 操作之前发生，无论在编辑会话中何时调用；然后，所有其他更改均会进行并提交。 |
| SharedPreferences.Editor.remove() | 按名称删除特定首选项。此操作在任何 put 操作之前发生，无论在编辑会话中何时调用；然后，所有其他更改均会进行并提交。 |
| SharedPreferences.Editor.putBoolean() | 按名称设置特定的布尔类型首选项。 |
| SharedPreferences.Editor.putFloat() | 按名称设置特定的浮点类型首选项。 |
| SharedPreferences.Editor.putInt() | 按名称设置特定的整数类型首选项。 |
| SharedPreferences.Editor.putLong() | 按名称设置特定的长整型首选项。 |
| SharedPreferences.Editor.putString() | 按名称设置特定的字符串类型首选项。 |
| SharedPreferences.Editor.putStringSet() | 按名称设置特定的字符串集合类型首选项。 |
| SharedPreferences.Editor.commit() | 提交此编辑会话中的所有更改。 |
| SharedPreferences.Editor.apply() | 与 commit() 方法类似，此方法提交此编辑会话中的所有首选项更改。但是，此方法会立即将更改提交到内存中的 SharedPreferences，但在应用程序生命周期内异步将更改提交到磁盘。 |

