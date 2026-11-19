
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

Most of the Fragment control's initialization happens in the onActivityCreated() callback method so that we initialize the WebView only once. The default configuration of the WebView control doesn't look pretty, so we make some configuration changes, remove the padding around the control, and make some settings so the browser fits nicely in the screen area provided. If we've received a request for a specific fruit or vegetable to load, we look up the URL and load it; otherwise, we load the "default" Web page of Andy's Veggie Garden about cherry tomatoes.

## Defining the Layout Files

Now that you've implemented your Fragment classes, you can place them in the appropriate layout resource files. You'll need to create two layout files. In landscape mode, you'll want a single activity_simple_fragments.xml layout file to host both Fragment components. In portrait mode, you'll want a comparable layout file that hosts only the ListFragment you implemented. The user interface of the WebViewFragment you implement will be generated at runtime.

Let's start with the landscape-mode layout resource, called res/layout-land/activity_simple_main.xml. Note that we store this activity_simple_fragments.xml resource file in a special resource directory for landscape mode use only. We discuss how to store alternative resources in this way in depth in Chapter 13, "Designing Compatible Applications." For now, suffice it to say that this layout will be automatically loaded whenever the device is in landscape mode.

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

Here, we have a fairly straightforward LinearLayout control wrapping another LinearLayout that has two child controls. One is a static Fragment component that references the custom ListFragment class you implemented. For the second region, where we want to put the WebViewFragment, we include a FrameLayout region that we will replace with our specific VeggieGardenWebViewFragment instance programmatically at runtime.

The resources stored in the normal layout directory will be used whenever the device is not in landscape mode (in other words, portrait mode). Here, we need to define two layout files. First, let’s define our static ListFragment in its own res/layout/activity_simple_fragments.xml file. It looks much like the previous version, without the second FragmentLayout control:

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

## Defining the Activity Classes

You're almost done. Now you need to define your Activity classes to host your Fragment components. You'll need two Activity classes: a primary class as well as a secondary class that is used only to display the VeggieGardenWebViewFragment when in portrait mode. Let's call the primary Activity class SimpleFragmentsActivity and the secondary Activity class VeggieGardenViewActivity.

As mentioned earlier, moving all your user interface logic to Fragment components greatly simplifies your Activity class implementation. For example, here is the complete implementation for the SimpleFragmentsActivity class:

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

Yup. That's all that is required. The VeggieGardenViewActivity class is only slightly more interesting:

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

Here, we check that we're in the appropriate orientation to be using this Activity. Then we create an instance of the VeggieGardenWebViewFragment and programmatically add it to the Activity, generating its user interface at runtime by replacing the R.id.list view, which is the root view of any Activity class. That's all that's needed to implement this simple sample application with Fragment components while including the Toolbar component as an ActionBar.

## Using the Android Support Library Package

Fragments are so important to the future of the Android platform that the Android team provided a compatibility library so that developers can update their legacy applications as far back as Android 1.6, if they so choose. This library was originally called the Compatibility Package and is now called the Android Support Library package.
