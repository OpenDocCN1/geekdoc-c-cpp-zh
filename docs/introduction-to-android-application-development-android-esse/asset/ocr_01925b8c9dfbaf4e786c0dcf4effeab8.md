as the type for the ActivityInstrumentationTestCase2 class. The class should be extended as follows:

```
public class PasswordMatcherTest extends ActivityInstrumentationTestCase2<PasswordMatcherActivity> { }
```

+   3. We have one more addition that must be made before we can write any test code, and that is to add a class constructor. Go ahead and add the following code to your class:

```
public PasswordMatcherTest() {
 super(PasswordMatcherActivity.class);
}
```

We are now ready to begin writing our tests for this project.

# Writing the Tests

There are a few standard steps to take when writing tests. First, we need to create a setup method that will provide our test class with any information that we will need to access from within the tests. This is the place where we want to access our PasswordMatcherActivity, which will allow us to gain access to any of the views that we may need throughout the tests. We must create a few variables for accessing our views in addition to importing any classes that may be required. Here are the import statements:

```
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
```

Here are the variables we need to access in our test project:

+   TextView title;
+   EditText password;
+   EditText matchingPassword;
+   Button button;
+   TextView passwordResult;
+   PasswordMatcherActivity passwordMatcherActivity;

And here is our setUp() method:

```
protected void setUp() throws Exception {
 super.setUp();
 passwordMatcherActivity = getActivity();
 title = (TextView) passwordMatcherActivity.findViewById(R.id.title);
 password = (EditText) passwordMatcherActivity.findViewById(R.id.password);
 (Continues)
```