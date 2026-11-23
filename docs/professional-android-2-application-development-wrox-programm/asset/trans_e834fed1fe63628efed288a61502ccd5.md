

```java
static final private int MENU_UPDATE = Menu.FIRST;

@Override
public boolean onCreateOptionsMenu(Menu menu) {
    super.onCreateOptionsMenu(menu);

    menu.add(0, MENU_UPDATE, Menu.NONE, R.string.menu_update);

    return true;
}
```

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
    super.onOptionsItemSelected(item);

    switch (item.getItemId()) {
    case (MENU_UPDATE): {
        refreshEarthquakes();
        return true;
    }
    }

    return false;
}
```

- 11. 现在添加一些交互。当用户从列表中选择地震时，通过打开对话框让用户查看更多详细信息。

- 11.1. 为点击项目时将显示的对话框创建一个新的 quake_details.xml 布局资源：

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:padding="10dp">
    <TextView
        android:id="@+id/quakeDetailsTextView"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:textSize="14dp"
        />
</LinearLayout>
```

- 11.2. 然后修改你的 onCreate 方法，为列表视图添加一个 ItemClickListener，每当点击地震项目时都会显示一个对话框：

```java
static final private int QUAKE_DIALOG = 1;
Quake selectedQuake;
```

```java
@Override
public void onCreate(Bundle icicle) {
    super.onCreate(icicle);
    setContentView(R.layout.main);

    earthquakeListView = (ListView)this.findViewById(R.id.earthquakeListView);

    earthquakeListView.setOnItemClickListener(new OnItemClickListener() {
        @Override
        public void onItemClick(AdapterView<?> av, View v, int _index,
                long arg3) {
            selectedQuake = earthquakes.get(_index);
            showDialog(QUAKE_DIALOG);
        }
    });

    int layoutID = android.R.layout.simple_list_item_1;
    aa = new ArrayAdapter<Quake>(this, layoutID , earthquakes);
    earthquakeListView.setAdapter(aa);

    refreshEarthquakes();
}
```

### 11.3. 现在重写 onCreateDialog 和 onPrepareDialog 方法以创建和填充地震详细信息对话框：

```java
@Override
public Dialog onCreateDialog(int id) {
    switch (id) {
    case QUAKE_DIALOG :
        LayoutInflater li = LayoutInflater.from(this);
        View quakeDetailsView = li.inflate(R.layout.quake_details, null);

        AlertDialog.Builder quakeDialog = new AlertDialog.Builder(this);
        quakeDialog.setTitle("Quake Time:");
        quakeDialog.setView(quakeDetailsView);

        return quakeDialog.create();
    }
    return null;
}

@Override
public void onPrepareDialog(int id, Dialog dialog) {
    switch (id) {
    case QUAKE_DIALOG :
        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");
        String dateFormat = sdf.format(selectedQuake.getDate());
        String quakeText = "Magnitude " + selectedQuake.getMagnitude() +
                '\n' + selectedQuake.getDetails() + '\n' +
                selectedQuake.getLink();

        AlertDialog quakeDialog = (AlertDialog)dialog;
        quakeDialog.setTitle(dateFormat);
        TextView tv = (TextView)quakeDialog.findViewById
                (R.id.quakeDetailsTextView);
        tv.setText(quakeText);

        break;
    }
}
```

### 11.4.

最后一步是将对话框链接化，使指向 USGS 的链接成为超链接。调整对话框的 XML 布局资源定义以包含 autolink 属性：

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:padding="10dp">
    <TextView
        android:id="@+id/quakeDetailsTextView"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:textSize="14dip"
        android:autoLink="all" />
</LinearLayout>
```

本示例中的所有代码片段都是第 5 章地震项目的一部分，可在 Wrox.com 下载。

再次启动你的应用程序。当你点击某个特定地震时，将出现一个对话框，部分遮挡列表，如图 5-7 所示。

## 摘要

本章的重点是绑定你的应用程序组件。

Intent 提供了一种多功能的消息传递系统，可让你在你的应用程序与其他应用程序之间传递意图，以执行操作和发出信号。你学习了如何使用隐式和显式 Intent 启动新的 Activity，以及如何通过运行时解析 Activity Intent 过滤器动态填充 Activity 菜单。

你了解了广播 Intent，并了解了它们如何用于在整个设备上发送消息，特别是为了支持基于系统和应用程序特定事件的事件驱动模型。

你学习了如何使用子 Activity 在 Activity 之间传递数据，以及如何使用 Dialog 显示信息并方便用户输入。

介绍并使用了适配器，将底层数据绑定到可视组件。特别是，你了解了如何使用数组适配器和简单游标适配器将列表视图绑定到数组列表和游标。

![](img/5eb9f29342b60beb1c2227e9ed685767_217_0.png)

图 5-7

最后，你学习了连接到 Internet 并使用远程馈送作为原生客户端应用程序数据源的基础知识。

你还学习了：

- 使用 linkify 在运行时向文本视图添加隐式 Intent。
- 哪些原生 Android 操作可供你扩展、替换或采用。
- 如何使用 Intent 过滤器让你自己的 Activity 成为处理来自你自己的或其他应用程序的操作请求的处理程序。
- 如何使用广播接收器监听广播 Intent。
- 如何将 Activity 用作对话框。

在下一章中，你将学习如何在应用程序内持久化信息。Android 提供了多种保存应用程序数据的机制，包括文件、简单偏好设置和功能齐全的关系数据库（使用 SQLite 数据库库）。第 6 章将重点介绍使用偏好设置和保存 Activity 状态，而第 7 章将考察内容提供程序和 SQLite 数据库。

## 文件、保存状态和偏好设置

## 本章内容

- 持久化简单应用程序数据
- 在会话之间保存 Activity 实例数据
- 创建偏好设置屏幕并管理应用程序偏好设置
- 保存和加载文件并管理本地文件系统
- 将静态文件作为外部资源包含

在本章中，你将了解 Android 中两种最简单但最通用的数据持久化技术——共享偏好设置和本地文件。

保存和加载数据对大多数应用程序至关重要。至少，Activity 每次移入后台时都应保存其用户界面（UI）状态。这样可以确保当 Activity 返回前台时呈现相同的 UI 状态，即使在此之前进程已被终止并重新启动。

你还可能需要保存用户应用程序偏好设置和 UI 选择或数据输入。Android 非确定性的 Activity 和应用程序生命周期使得在会话之间持久化 UI 状态和应用程序数据变得尤为重要。Android 提供了多种保存应用程序数据的替代方案，每种都针对特定需求进行了优化。

共享偏好设置是一种简单、轻量级的键/值对机制，用于保存原始应用程序数据，最常见的是用户的应用程序偏好设置。Android 还通过专用方法和正常的 Java.IO 类提供对本地文件系统的访问。

## 保存简单应用程序数据

Android 中的数据持久化技术提供了在速度、效率和稳健性之间取得平衡的选项。

- 共享偏好设置 当存储 UI 状态、用户偏好设置或应用程序设置时，你需要一种轻量级机制来存储一组已知的值。共享偏好设置允许你将原始数据的键/值对组保存为命名偏好设置。
- 保存的应用程序状态 Activity 包括专用事件处理程序，用于在应用程序移入后台时记录当前 UI 状态。
- 文件 这并不美观，但有时写入和读取文件是唯一的选择。Android 允许你在设备的内部或外部媒体上创建和加载文件。

有两种轻量级技术用于为 Android 应用程序保存简单应用程序数据——共享偏好设置和一对用于保存 Activity 实例详细信息的事件处理程序。两种机制都使用名称/值对（NVP）机制来存储简单的原始值。

使用 SharedPreferences 类，你可以在应用程序中创建命名的键/值对映射，这些映射可以在同一应用程序上下文中运行的应用程序组件之间共享。

共享偏好设置支持原始类型 Boolean、string、float、long 和 integer，使其成为快速存储默认值、类实例变量、当前 UI 状态和用户偏好设置的理想手段。它们最常用于在用户会话之间持久化数据以及在应用程序组件之间共享设置。

Activity 还提供 onSaveInstanceState 处理程序。它专门用于在 Activity 因资源密集型运行时而有资格被终止时持久化 UI 状态。

该处理程序的工作方式类似于共享偏好设置机制。它提供一个 Bundle 参数，表示原始类型的键/值映射，可用于保存 Activity 的实例值。然后将此 Bundle 作为参数传递给 onCreate 和 onRestoreInstanceState 方法处理程序。

此 UI 状态 Bundle 应用于记录 Activity 在意外关闭后重新显示时呈现相同 UI 所需的值。

## 创建和保存偏好设置

要创建或修改共享偏好设置，请在应用程序上下文上调用 getSharedPreferences，传入要更改的共享偏好设置的名称。共享偏好设置在应用程序的组件之间共享，但对其他应用程序不可用。

要修改共享偏好设置，请使用 SharedPreferences.Editor 类。通过在要更改的共享偏好设置对象上调用 edit 来获取 Editor 对象。要保存编辑，请在 Editor 上调用 commit，如清单 6-1 所示。

