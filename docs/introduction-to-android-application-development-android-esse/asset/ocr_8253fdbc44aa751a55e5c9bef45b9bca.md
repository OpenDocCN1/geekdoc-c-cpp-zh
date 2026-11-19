![](bbox=[0.153, 0.093, 0.838, 0.453])

Figure 21.9 Android Studio showing that the testPreConditions() method has failed the test.

A failed test means that the expected results do not match the actual results. The icon lets you know that a test has failed. In the case that the test failed, you would see a window like the one depicted in Figure 21.9.

# # Adding Additional Tests

The test project includes a few additional tests, but we will cover only one of those tests here, as they are very similar. Please see the PasswordMatcherTest class for the full code listing that provides all the test methods. The test that we will discuss is the testMatchingPasswords() method. As the name of the method suggests, this test will determine if the passwords we provide the application match and, if so, will let us know if the expected visual outcome of the test matches what the application actually outputs when provided with the matching password inputs.

Here is our testMatchingPasswords() method:

```
public void testMatchingPasswords() {
TouchUtils.clickView(this, password);
```