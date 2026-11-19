

public int getShownIndex() {
    int index = 1;
    Bundle args = getArguments();
    if (args == null) {
        index = args.getInt("index", -1);
    }

    if (index == -1) {
        Log.e(DEBUG_TAG, "Not an array index.");
    }

    return index;
}

@Override
public void onActivityCreated(Bundle savedInstanceState) {
    super.onActivityCreated(savedInstanceState);

    String[] veggieUrls = getResources().getStringArray(
            R.array.veggieurls_array);
    int veggieUrlIndex = getShownIndex();

    WebView webview = getWebView();
    webview.setPadding(0, 0, 0, 0);
    webview.getSettings().setLoadWithOverviewMode(true);
    webview.getSettings().setUseWideViewPort(true);

    if (veggieUrlIndex == 1) {
        String veggieUrl = veggieUrls[veggieUrlIndex];
        webview.loadUrl(veggieUrl);
    } else {
        String veggieUrl = "http://andys-veggie-garden." +
                "appspot.com/cherrytomatoes";
        webview.loadUrl(veggieUrl);
    }
}

大部分 Fragment 控件的初始化工作都在 onActivityCreated() 回调方法中完成，以便我们只初始化一次 WebView。WebView 控件的默认配置看起来不太美观，因此我们做了一些配置更改，移除控件周围的内边距，并进行一些设置，使浏览器能够很好地适应提供的屏幕区域。如果我们收到了加载特定水果或蔬菜的请求，我们会查找 URL 并加载它；否则，我们会加载 Andy's Veggie Garden 关于樱桃番茄的“默认”网页。

## 定义布局文件

现在你已经实现了 Fragment 类，可以将它们放入相应的布局资源文件中。你需要创建两个布局文件。在横屏模式下，你需要一个名为 activity_simple_fragments.xml 的单一布局文件来托管两个 Fragment 组件。在竖屏模式下，你需要一个类似的布局文件，仅托管你实现的 ListFragment。你实现的 WebViewFragment 的用户界面将在运行时生成。

让我们从横屏模式的布局资源开始，名为 res/layout-land/activity_simple_main.xml。请注意，我们将此 activity_simple_fragments.xml 资源文件存储在仅用于横屏模式的特殊资源目录中。我们将在第 13 章“设计兼容应用程序”中深入讨论如何以这种方式存储替代资源。目前，只需知道当设备处于横屏模式时，此布局将自动加载即可。

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <include
        android:id="@+id/toolbar"
        layout="@layout/tool_bar" />
    <LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:baselineAligned="false">
        <fragment
        android:name="com.introtoandroid.simplefragments.VeggieGardenListFragment"
        android:id="@+id/list"
        android:layout_weight="1"
        android:layout_width="200dp"
        android:layout_height="match_parent" />
        <FrameLayout
            android:id="@+id/veggieentry"
            android:layout_weight="4"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
    </LinearLayout>
</LinearLayout>
```

这里，我们有一个相当简单的 LinearLayout 控件，它包装了另一个包含两个子控件的 LinearLayout。其中一个是静态 Fragment 组件，引用了你实现的自定义 ListFragment 类。对于第二个区域（我们想要放置 WebViewFragment 的地方），我们包含一个 FrameLayout 区域，将在运行时以编程方式用我们特定的 VeggieGardenWebViewFragment 实例替换它。

存储在普通布局目录中的资源将在设备不处于横屏模式（换句话说，竖屏模式）时使用。在这里，我们需要定义两个布局文件。首先，让我们在其自己的 res/layout/activity_simple_fragments.xml 文件中定义静态 ListFragment。它与之前的版本非常相似，只是没有第二个 FragmentLayout 控件：

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".SimpleFragmentActivity">
    <include
        android:id="@+id/toolbar"
        layout="@layout/tool_bar" />
    <fragment
        android:name="com.introtoandroid.simplefragments.VeggieGardenListFragment"
        android:id="@+id/list"
        android:layout_width="1"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        tools:layout="@layout/activity_simple_fragments" />
</LinearLayout>
```

## 定义 Activity 类

你快完成了。现在你需要定义 Activity 类来托管你的 Fragment 组件。你需要两个 Activity 类：一个主类，以及一个仅在竖屏模式下用于显示 VeggieGardenWebViewFragment 的辅助类。让我们将主 Activity 类命名为 SimpleFragmentsActivity，辅助 Activity 类命名为 VeggieGardenViewActivity。

如前所述，将所有用户界面逻辑移至 Fragment 组件大大简化了 Activity 类的实现。例如，以下是 SimpleFragmentsActivity 类的完整实现：

```java
public class SimpleFragmentsActivity extends AppCompatActivity {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_simple_fragments);
        Toolbar toolbar;
        toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
    }
}
```

没错。所需的就是这些。VeggieGardenViewActivity 类稍微有趣一些：

```java
public class VeggieGardenViewActivity extends AppCompatActivity {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        if (getResources().getConfiguration().orientation ==
            Configuration.ORIENTATION_LANDSCAPE) {
            finish();
            return;
        }

        if (savedInstanceState == null) {
            setContentView(R.layout.activity_simple_fragments);
        }

        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        VeggieGardenWebViewFragment details = new VeggieGardenWebViewFragment();
        details.setArguments(getIntent().getExtras());

        FragmentManager fm = getFragmentManager();
        FragmentTransaction ft = fm.beginTransaction();
        ft.replace(R.id.list, details);
        ft.commit();
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        if (item.getItemId() == android.R.id.home) {
            onBackPressed();
            return true;
        }

        return super.onOptionsItemSelected(item);
    }
}
```

在这里，我们检查是否处于适合使用此 Activity 的适当方向。然后，我们创建 VeggieGardenWebViewFragment 的实例，并以编程方式将其添加到 Activity 中，在运行时通过替换 R.id.list 视图（即任何 Activity 类的根视图）来生成其用户界面。只需这些，就可以使用 Fragment 组件实现这个简单的示例应用程序，并将 Toolbar 组件作为 ActionBar 包含在内。

## 使用 Android 支持库包

Fragment 对 Android 平台的未来至关重要，因此 Android 团队提供了一个兼容性库，以便开发者如果愿意，可以将其旧版应用程序更新，支持版本可回溯至 Android 1.6。此库最初称为 Compatibility Package，现在称为 Android Support Library 包。

