receiving a click. After the Button receives the click from the test, you should finally see the `TextView` display as visible, and the `PasswordMatcherActivity` should now display a green success notice that reads Passwords match! (see Figure 21.10).

After we run our test, we should see that the test passes, and this means that the application responded as expected (see Figure 21.11).

Here are just a few classes, located in the android.test package that you may want to be aware of. For a full listing with descriptions, see the Android documentation here: http://d.android.com/reference/android/test/package-summary.html

+   - ActivityInstrumentationTestCase2<?>: used for functional testing of a single Activity
+   - MoreAsserts: used to provide additional assertion methods specific to Android
+   - TouchUtils: used to perform touch events
+   - ViewAsserts: used to provide assertion methods for making assertions about views

![](bbox=[0.33, 0.42, 0.66, 0.82])

Figure 21.10 The PasswordMatcher application displays a TextView with a green color indicating that the passwords entered match.