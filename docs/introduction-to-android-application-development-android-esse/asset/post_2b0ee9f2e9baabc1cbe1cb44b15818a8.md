
The steps for creating the PasswordMatcherTest java class are as follows:

- 1. In Android Studio, select the Edit Configurations... option from the Run/Debug Configurations drop-down (see Figure 21.2).
- 2. On the Run/Debug Configurations window, click the Add New Configuration icon (+) and choose Android Tests (see Figure 21.3).
- 3. A new Android Tests configuration will appear for editing. Provide a Name such as app tests, select the Module of app from the drop-down, and select the Show chooser dialog option of the Target Device setting (see Figure 21.4).
- 4. Click the OK button and you should now see the app tests configuration selected as the Run/Debug Configuration (see Figure 21.5).
- 5. Now we need to create the PasswordMatcherTest class. If you are working in the symbolic Android view of Android Studio, which is the default project view, right-click the app/java/com.introtoandroid.passwordmatcher (androidTest) directory, and select New, Java Class. If you are working in the traditional Project view of Android Studio, right-click the app/src/androidTest/java/com.introtoandroid.passwordmatcher directory and select New, Java Class. The Create New Class dialog will appear; then enter the Name of PasswordMatcherTest (Figure 21.6). Click OK to create the PasswordMatcherTest class.

Now that our test class has been created, in Figure 21.7 we can see the folder structure showing the PasswordMatcherTest class, visible from the symbolic Android view (left) and from the traditional Project view (right).

Let's go ahead and prepare the class for writing our test code by following these steps:

- 1. In the PasswordMatcherTest file, import the ActivityInstrumentationTestCase2 class. This class allows us to write functional tests for the PasswordMatcherActivity class. The import should look as follows:
- 2. We must also extend the PasswordMatcherTest class with the ActivityInstrumentationTestCase2 and provide the PasswordMatcherActivity as the type for the ActivityInstrumentationTestCase2 class. The class should be extended as follows:

```
public class PasswordMatcherTest extends ActivityInstrumentationTestCase2<PasswordMatcherActivity> { }
```

- 3. We have one more addition that must be made before we can write any test code, and that is to add a class constructor. Go ahead and add the following code to your class:

```
public PasswordMatcherTest() {
 super(PasswordMatcherActivity.class);
}
```

We are now ready to begin writing our tests for this project.

## Writing the Tests

There are a few standard steps to take when writing tests. First, we need to create a setup method that will provide our test class with any information that we will need to access from within the tests. This is the place where we want to access our PasswordMatcherActivity, which will allow us to gain access to any of the views that we may need throughout the tests. We must create a few variables for accessing our views in addition to importing any classes that may be required. Here are the import statements:

```
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
```

Here are the variables we need to access in our test project:

- TextView title;
- EditText password;
- EditText matchingPassword;
- Button button;
- TextView passwordResult;
- PasswordMatcherActivity passwordMatcherActivity;

And here is our setUp() method:

```
protected void setUp() throws Exception {
 super.setUp();
 passwordMatcherActivity = getActivity();
 title = (TextView) passwordMatcherActivity.findViewById(R.id.title);
 password = (EditText) passwordMatcherActivity.findViewById(R.id.password);
 matchingPassword = (EditText) passwordMatcherActivity.findViewById(R.id.matchingPassword);
 button = (Button) passwordMatcherActivity.findViewById(R.id.matchButton);
 passwordResult = (TextView) passwordMatcherActivity.findViewById(R.id.passwordResult);
}
```

The setup() method gets the PasswordMatcherActivity using the getActivity() method, so that we can start accessing our views using the findViewById method.

Now we can begin writing test cases to ensure that our application is behaving correctly. We should start by testing the initial state of the application to make sure the starting state is correct. Even though the initial state will always be the same, it is a good idea to know that the application starts as expected, because if something is not working correctly when our application begins changing state, we have already verified that our starting state is as expected, and that rules out the starting state from being the culprit.

> **Tip** When using JUnit 3 for Android testing, all test case methods must begin with the word test, such as testPreConditions() or testMatchingPasswords(). Prepending the word test to method names lets JUnit 3 know that the method is in fact a test method and not just a standard method. Only the methods that start with the word test will be run as test cases.

The elements of our application that change their state during execution are the two EditText elements and the TextView result notice. Ensuring that our test starts with the correct inputs gives us confidence that our actual test methods will start with the correct values. Let's begin by writing our very first test case for making sure the starting state of our application is as expected.

```
public void testPreConditions() {
String t = title.getText().toString();
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.matcher_password_title), t);
String p = password.getText().toString();
String pHint = password.getHint().toString();
int pInput = password.getInputType();
assertEquals(EMPTY_STRING, p);
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.password), pHint);
assertEquals(129, pInput);
String mp = matchingPassword.getText().toString();
String mpHint = matchingPassword.getHint().toString();
int mpInput = matchingPassword.getInputType();
assertEquals(EMPTY_STRING, mp);
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.matching_password), mpHint);
assertEquals(129, mpInput);
String b = button.getText().toString();
assertEquals(passwordMatcherActivity.getResources()
.getString(R.string.match_password_button), b);
int visibility = passwordResult.getVisibility();
assertEquals(View.GONE, visibility);
}
```

## Android Unit-Testing APIs and Assertions

Before we run our first test, let's take a moment to introduce assertions. If you are new to unit testing, you probably have not yet been exposed to the assert methods. An assertion compares the expected value the application should be creating (the expected value provided by you) with the actual value that the test receives upon running the application.

There are many standard JUnit assertion methods that you have at your disposal, but there are also many Android-specific assertion methods.

The testPreConditions() method begins by getting the text value of the TextView with the id of title. We then use the assertEquals() method and pass in the value that our test expects of text attribute to be, with the value that the getText() method actually provides. When you run the test, if the values are equal, this means that one particular assertion of the test passes. We continue getting the text value, hint value, and inputType of both EditText fields, and use the assertEquals() method to make sure the expected value matches the actual value. We also get the text value of the Button and check to see if it matches the expected value. We finish the method by making sure that the visibility of the passwordResult notice is not showing and is equal to the View.GONE value.

If all of the assertions pass, this means that the entire test should pass and that the starting values of our application are the values they are supposed to be.

## Running Your First Test Using Android Studio

To run your first test using Android Studio, select your app tests configuration (see Figure 21.5) in Android Studio, and then click the Run icon.

![](img/931f28a06e14c31e8292242490ebd567_521_0.png)

Figure 21.2 Selecting the Edit Configurations... option of Android Studio for creating a test configuration.

![](img/931f28a06e14c31e8292242490ebd567_522_0.png)

Figure 21.3 Adding a new Android Tests configuration.

![](img/931f28a06e14c31e8292242490ebd567_522_1.png)

Figure 21.4 Configuring the app tests configuration.

![](img/931f28a06e14c31e8292242490ebd567_523_0.png)

Figure 21.5 The app tests configuration selected.

![](img/931f28a06e14c31e8292242490ebd567_523_1.png)

Figure 21.6 Creating the PasswordMatcherTest class.

![](img/931f28a06e14c31e8292242490ebd567_523_2.png)

Figure 21.7 Viewing the test project directory structure from the symbolic Android view (left) and from the traditional Project view (right).
