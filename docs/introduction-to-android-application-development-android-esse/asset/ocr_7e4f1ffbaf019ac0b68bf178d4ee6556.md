![](bbox=[0.253, 0.102, 0.746, 0.477])

Figure 9.2 Improved screen workflow with fragments.

attached automatically. The Fragment components themselves keep track of their own state using their own lifecycle. Naturally, you can mix fragments with View controls directly in an Activity class. The Activity class will be responsible for managing the View controls, as normal.

The Activity must focus on managing its Fragment classes. Coordination between an Activity and its Fragment components is facilitated by the FragmentManager (android.app.FragmentManager). The FragmentManager is acquired from the getFragmentManager() method, which is available within the Activity and Fragment classes. When using the support library, coordination is facilitated by the FragmentManager (android.support.v4.app.FragmentManager) and is acquired from the getSupportFragmentManager() method of the FragmentActivity support APIs.

# Defining Fragments

Fragment implementations that have been defined as regular classes within your application can be added to your layout resource files by using the <fragment> XML tag and then loaded into your Activity using the standard setContentView() method, which is normally called in the onCreate() method of your Activity.

When you reference a Fragment class that you have defined in your application package in an XML layout file, use the <fragment> tag. This tag has a few important attributes.