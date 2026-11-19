```
android:toDegrees="-140*"
android:pivotX="50*"
android:pivotY="50*"
android:duration="10000" />
</set>
```

# Using Tweened Animation Sequence Resources Programmatically

If we go back to the earlier example of a BitmapDrawable, we can now include some animation simply by adding the following code to load the animation resource file spin.xml and set the animation in motion:

```
ImageView flagImageView =
(ImageView)findViewById(R.id.ImageView01);
flagImageView.setImageResource(R.drawable.flag);
...
Animation an =
AnimationUtils.loadAnimation(this, R.anim.spin);
flagImageView.startAnimation(an);
```

Now you have your graphic animation. Notice that we loaded the animation using the base class object Animation.You can also extract specific animation types using the subclasses that match: RotateAnimation, ScaleAnimation, TranslateAnimation, and AlphaAnimation (found in the android.view.animation package). There are a number of different interpolators you can use with your tweened animation sequences.

# Working with Menus

You can also include menu resources in your project files. Similar to animation resources, menu resources are not tied to a specific control but can be reused in any menu control.

# Defining Menu Resources in XML

Each menu resource (which is a set of individual menu items) is stored as a specially formatted XML file in the res/menu directory and is compiled into the application package at build time.

Here is an example of a simple menu resource file called res/menu/speed.xml that defines a short menu with four items in a specific order:

```
<menu xmlns:android="http://schemas.android.com/apk/res/android"
<item
android:id="+@id/start"
android:title="Start!"
android:orderInCategory="1"/>item>
```