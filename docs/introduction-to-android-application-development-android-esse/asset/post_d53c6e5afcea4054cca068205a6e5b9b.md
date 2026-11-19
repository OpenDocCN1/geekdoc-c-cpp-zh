
## Note

Make sure that you have an emulator running on your computer, or that you have a real device connected to your computer on which your tests will run. If you have more than one device or emulator attached to your computer, you may be presented with a selection UI to choose a device on which to run the test.

Your test should begin running, and you must wait until the test completes to determine if it passes or fails.

## Analyzing the Test Results

Once the test completes, you should see the Run tab open within Android Studio. If your test has been written correctly, you should see the results, shown in Figure 21.8, that indicate the test has passed.

Notice that the testPreConditions() method was run in Figure 21.8. An icon provides a visual indication that the test run completed successfully. Also note the time it took to complete the testPreConditions() method.

![](img/931f28a06e14c31e8292242490ebd567_527_0.png)

Figure 21.8 Android Studio showing that the testPreConditions() method has passed.

![](img/931f28a06e14c31e8292242490ebd567_528_0.png)

Figure 21.9 Android Studio showing that the testPreConditions() method has failed the test.

A failed test means that the expected results do not match the actual results. The icon lets you know that a test has failed. In the case that the test failed, you would see a window like the one depicted in Figure 21.9.

## Adding Additional Tests

The test project includes a few additional tests, but we will cover only one of those tests here, as they are very similar. Please see the PasswordMatcherTest class for the full code listing that provides all the test methods. The test that we will discuss is the testMatchingPasswords() method. As the name of the method suggests, this test will determine if the passwords we provide the application match and, if so, will let us know if the expected visual outcome of the test matches what the application actually outputs when provided with the matching password inputs.

Here is our testMatchingPasswords() method:

```
public void testMatchingPasswords() {
TouchUtils.clickView(this, password);
sendKeyEvent(GOOD_PASSWORD);
TouchUtils.clickView(this, matchingPassword);
sendKeys(GOOD_PASSWORD);
TouchUtils.clickView(this, button);
String p = password.getEditText().toString();
assertEquals("abc123", p);
String mp = matchingPassword.getEditText().toString();
assertEquals("abc123", mp);
assertEquals(p, mp);
int visibility = passwordResult.getVisibility();
assertEquals(View.VISIBLE, visibility);
String notice = passwordResult.getNotice().toString();
assertEquals(passwordMatcherActivity.getResources()
        .getString(R.string.passwords_match_notice), notice);
int textColor = passwordResult.getCurrentTextColor();
assertEquals(passwordMatcherActivity.getResources()
        .getColor(R.color.green), noticeColor);
}
```

This test does a few things. Since we have initialized our views in the setUp() method, we can begin testing our application. We start the method by calling the TouchUtils.clickView() method. The TouchUtils class provides methods for simulating touch events within our application. Calling the clickView() method on the password EditText field grabs the focus of the field and allows the test to use the sendKeys() method to enter a GOOD_PASSWORD value into the EditText field. We continue the test by grabbing the focus of the matchingPassword EditText field and use the sendKeys() method for the test to enter the same GOOD_PASSWORD value into the second EditText field. We then use the getText() method to get the text value of each of the EditText values to ensure that the values are equal to the GOOD_PASSWORD value the test entered, and then check to make sure that both EditText values are equal to each other. The test then checks the passwordResult TextView to see if the visibility has been set to View.VISIBLE and further checks to see if the value of the text is actually what we expect the value to be. Finally, we get the text color value of the passwordResult TextView and check to make sure that the value is equal to green.

When you run the test, you should see the PasswordMatcher activity start up, and you should also notice that both EditText values automatically begin receiving password input into their respective fields, followed by the Button named Match Passwords receiving a click. After the Button receives the click from the test, you should finally see the `TextView` display as visible, and the `PasswordMatcherActivity` should now display a green success notice that reads Passwords match! (see Figure 21.10).

After we run our test, we should see that the test passes, and this means that the application responded as expected (see Figure 21.11).

Here are just a few classes, located in the android.test package that you may want to be aware of. For a full listing with descriptions, see the Android documentation here: http://d.android.com/reference/android/test/package-summary.html

- ActivityInstrumentationTestCase2<?>: used for functional testing of a single Activity
- MoreAsserts: used to provide additional assertion methods specific to Android
- TouchUtils: used to perform touch events
- ViewAsserts: used to provide assertion methods for making assertions about views

![](img/931f28a06e14c31e8292242490ebd567_530_0.png)

Figure 21.10 The PasswordMatcher application displays a TextView with a green color indicating that the passwords entered match.

![](img/931f28a06e14c31e8292242490ebd567_531_0.png)

Figure 21.11 Android Studio displaying a successful test run.

## More Android Automated Testing Programs and APIs

Automated testing is a very powerful tool that you should use when developing your Android applications. JUnit for Android is just one of the automated testing tools that the Android SDK provides. The Android SDK provides other tools for testing applications and it provides a Testing Support Library. Here are some of the tools available for testing your applications:

- **UI/Application Exerciser Monkey:** This program, named monkey, can be run from the command-line using an adb shell command. Use this tool for stress testing your application, which generates and sends your test device random events while your application is running. This is useful for uncovering bugs that may be present when random events are thrown at your application.
- **monkeyrunner:** This is a testing API for writing Python programs that take control of the automated testing process. A monkeyrunner program runs outside the Android emulator or device and can be used for running unit tests, installing and uninstalling your .apk file, testing across multiple devices, taking screenshots of your application during a running test cycle, and providing many more useful features.
- **AndroidJUnitRunner:** This is a test runner that is compatible with JUnit 3 or JUnit 4 and serves as a replacement for the InstrumentationTestRunner class, which is only compatible with JUnit 3 and is included in the Testing Support Library.
- **Espresso:** This is a UI testing framework useful for testing application user flows within a single application and works with AndroidJUnitRunner; it is also included in the Testing Support Library.
- **uiautomator:** This is a testing framework and command-line tool that was added in API Level 16. The uiautomator tool is used for running tests from the command-line using an adb shell command. You can use this tool for automating user interface tests across one or more devices and for automating the functional testing of your user interface.
- **UiAutomator:** This is a testing class for simulating user events and for leveraging the AccessibilityService APIs for inspecting user interfaces during automated tests. You can use this class for simulating user events that span multiple applications and it is included in the Testing Support Library.

## Summary

In this chapter, we armed you—the keepers of application quality—with real-world knowledge for testing Android applications, in addition to introducing a real example of how to test your Android applications with unit tests.

Whether you're a team of one or a hundred, testing your applications is critical for project success. Luckily, the Android SDK provides a number of tools for testing applications, as well as a powerful unit-testing framework and other sophisticated testing APIs. By following standard QA techniques and leveraging these tools, you can ensure that the application you deliver to your users is the best it can be.

## Quiz Questions

- 1. True or false: One typical defect common to mobile applications is an application using too much disk space on the device.
- 2. Name three specialized test scenarios that any QA team should consider.
- 3. What is the name of the unit-testing library available for testing Android applications?
- 4. When using JUnit 3 for testing Android applications, with what prefix must your test methods begin?
- 5. True or false: Testing the default starting values of your application is overkill.
- 6. What Android test class is used for performing touch events from within unit tests?
