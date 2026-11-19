![](bbox=[0.335, 0.098, 0.635, 0.498])

Figure 10.9 The SimpleTabs application implements a TabLayout and ViewPager.

# Navigation Drawer

Use the navigation drawer when you have more than three top-level sections within your application and if you need to provide quick access to lower-level sections in addition to the top-level sections. Figure 10.10 shows an application using a navigation drawer. More information on using the navigation drawer can be found at the Android documentation website: http://d.android.com/training/implementing-navigation/nav-drawer.html.

To add a navigation drawer, you must first add the appcompat-v7 and design support libraries as dependencies in your build.gradle app module file. Here is what the dependencies look like after adding them:

```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:23.0.0'
    compile 'com.android.support:design:23.0.0'
}
```