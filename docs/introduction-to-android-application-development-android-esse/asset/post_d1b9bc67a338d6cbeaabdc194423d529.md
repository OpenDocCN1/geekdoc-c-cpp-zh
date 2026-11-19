
- WebViewFragment (android.webkit.WebViewFragment): This type of Fragment hosts a WebView control to easily render Web content. Your application will still need the android.permission.INTERNET permission to access the Internet.

- DialogFragment (android.app.DialogFragment): Decoupling user interface functionality from your Activity classes means you won’t want your dialogs managed by the Activity either. Instead, you can use this class to host and manage Dialog controls as fragments. Dialogs can be traditional pop-ups or embedded. We discuss dialogs in Chapter 10, “Architecting with Patterns.”

**Note**

For a complete list of the different types of special fragments, see the Fragment reference documentation and look for the different subclasses available here: http://d.android.com/reference/android/app/Fragment.html.

## Designing Fragment-Based Applications

At the end of the day, Fragment-based applications are best learned by example. Therefore, we’ll work through a fairly straightforward example to help nail down the many concepts we have discussed thus far in the chapter. To keep things simple, we will target a specific version of the Android platform: Android Marshmallow. However, you will soon find that you can also create Fragment-based applications for almost any device by using the Android Support Package.

**Tip**

Many of the code examples provided in this section are taken from the SimpleFragments application. The source code for the SimpleFragments application is provided for download on the book’s website (http://introductiontoandroid.blogspot.com).

Andy (a fictitious robot) is a fan of gardening and has many fruits and vegetables growing in his garden. Let’s make a simple application with a ListView of fruit and vegetable names. Clicking a ListView item will load a WebView control and display a specific webpage associated with that fruit or vegetable. To keep things simple, we’ll store our fruit and vegetable list, and Web-page URLs in string array resources. (See the sample code provided for download on this book’s website for a complete implementation.)

So how will our fragments work? We will use a ListFragment for the fruit and vegetable list, and a WebViewFragment to display each associated Web page. In portrait mode, we will display one fragment per screen, requiring two Activity classes, as shown in Figure 9.3. In this sample, we will be using the AppCompatActivity class (android.support.v7.app.AppCompatActivity).

In landscape mode, we will display both fragments on the same screen within the same AppCompatActivity class, as shown in Figure 9.4.

![](img/931f28a06e14c31e8292242490ebd567_254_0.png)

Figure 9.3 One fragment per Activity/screen.

![](img/931f28a06e14c31e8292242490ebd567_254_1.png)

Figure 9.4 Both fragments in a single Activity/screen.

## Implementing a ListFragment

Let's begin by defining a custom ListFragment class called VeggieGardenListFragment to host our fruit and vegetable names. This class will need to determine whether the second Fragment, the VeggieGardenWebViewFragment, should be loaded or if ListView clicks should simply cause the VeggieGardenViewActivity to be launched:

```java
public class VeggieGardenListFragment extends ListFragment implements FragmentManager.OnBackStackChangedListener {

    private static final String DEBUG_TAG = "VeggieGardenListFragment";
    int mCurPosition = 1;
    boolean mShowTwoFragments;

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);

        getListView().setChoiceMode(ListView.CHOICE_MODE_SINGLE);
        String[] veggies = getResources().getStringArray(
                R.array.veggies_array);
        setListAdapter(new ArrayAdapter<>(getActivity(),
                android.R.layout.simple_list_item_activated_1, veggies));

        View detailsFrame = getActivity().findViewById(R.id.veggieentry);
        mShowTwoFragments = detailsFrame != null
                && detailsFrame.getVisibility() == View.VISIBLE;

        if (savedInstanceState != null) {
            mCurPosition = savedInstanceState.getInt("curChoice", 0);
        }

        if (mShowTwoFragments == true || mCurPosition != 1) {
            viewVeggieInfo(mCurPosition);
        }

        getFragmentManager().addOnBackStackChangedListener(this);
    }

    @Override
    public void onBackStackChanged() {
        VeggieGardenWebViewFragment details =
            (VeggieGardenWebViewFragment) getFragmentManager()
            .findFragmentById(R.id.veggieentry);
        if (details != null) {
            mCurPosition = details.getShowIndex();
            getListView().setItemChecked(mCurPosition, true);
        }
        if (mShowTwoFragments) {
            viewVeggieInfo(mCurPosition);
        }
    }

    @Override
    public void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt("curChoice", mCurPosition);
    }

    @Override
    public void onListItemClick(ListView l, View v, int position, long id) {
        viewVeggieInfo(position);
    }

    void viewVeggieInfo(int index) {
        mCurPosition = index;
        if (mShowTwoFragments == true) {
        // Check what fragment is currently shown, replace if needed,
        VeggieGardenWebViewFragment details =
            (VeggieGardenWebViewFragment) getFragmentManager()
                .findFragmentById(R.id.veggieentry);
        if (details == null || details.getShowIndex() != index) {
            VeggieGardenWebViewFragment newDetails = VeggieGardenWebViewFragment
                .newInstance(index);

            FragmentManager fm = getFragmentManager();
            FragmentTransaction ft = fm.beginTransaction();
            ft.replace(R.id.veggieentry, newDetails);
            if (index != 1) {
                String[] veggies = getResources().getStringArray(
                    R.array.veggies_array);
                String strBackStackTagName = veggies[index];
                ft.addToBackStack(strBackStackTagName);
            }

            ft.setTransition(FragmentTransaction.TRANSIT_FRAGMENT_FADE);
            ft.commit();
        } else {
            Intent intent = new Intent();
            intent.setClass(getActivity(), VeggieGardenViewActivity.class);
            intent.putExtra("index", index);
            startActivity(intent);
        }
        }
    }
}
```

Most of the Fragment control's initialization happens in the onActivityCreated() callback method so that we initialize the ListView only once. We then check to see which display mode we want to be in by checking to see if our second component is defined in the layout. Finally, we leave the display details to the helper method called viewVeggieInfo(), which is also called whenever an item in the ListView control is clicked.

The logic for the viewVeggieInfo() method takes into account both display modes. If the device is in portrait mode, the VeggieGardenViewActivity is launched via Intent. However, if the device is in landscape mode, we have some Fragment finagling to do.

Specifically, the FragmentManager is used to find the existing VeggieGardenWebViewFragment by its unique identifier (R.id.veggieentry, as defined in the layout resource file). Then, a new VeggieGardenWebViewFragment instance is created for the new fruit or vegetable Web page being requested. Next, a FragmentTransaction is started, in which the existing VeggieGardenWebViewFragment is replaced with the new one. We put the old one on the back stack so that the Back button works nicely, set the transition animation to fade between the blog entries, and commit the transaction, thus causing the screen to update asynchronously.

Finally, we can monitor the back stack with a call to the addOnBackStackChangedListener() method. The callback onBackStackChanged() updates the list to the current selected item. This provides a robust way to keep the ListView item selection synchronized with the currently displayed Fragment both when adding a new Fragment to the back stack and when removing one, such as when the user presses the Back button.

## Implementing a WebViewFragment

Next, we create a custom WebViewFragment class called VeggieGardenWebViewFragment to host the webpage related to each fruit or vegetable. This Fragment class does little more than determine which Web page URL to load and then load it in the WebView control.

```java
public class VeggieGardenWebViewFragment extends WebViewFragment {

    private static final String DEBUG_TAG = "WebViewFragment";

    public static VeggieGardenWebViewFragment newInstance(int index) {
        Log.v(DEBUG_TAG, "Creating new instance: " + index);
        VeggieGardenWebViewFragment fragment =
                new VeggieGardenWebViewFragment();

        Bundle args = new Bundle();
        args.putInt("index", index);
        fragment.setArguments(args);

        return fragment;
    }
}
```
