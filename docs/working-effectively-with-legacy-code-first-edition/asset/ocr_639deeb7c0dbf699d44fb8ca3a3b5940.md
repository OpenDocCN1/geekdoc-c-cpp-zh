```
if (dlg.wasSubmitted()) {
    q_dispatcher.undelastSubmission(O);
    flag = true;
}
else
    if (status == IDADORT) {
        if (flag = false;
    }
}
...
```

When we have the UI-specific work pushed down in a new subclass (WindowsOffMarketValidator), we can create another subclass for testing. All it has to do is null out the showMessage behavior:

```
class TestingOffMarketTradeValidator
    : public OffMarketTradeValidator
{
protected:
    virtual void showMessage() {}
};
```

Now we have a class that we can test that doesn't have any dependencies on the UI. Is using inheritance in this way ideal? No, but it helps us get part of the logic of a class under test. When we have tests for OffMarketTradeValidator, we can start to clean up the retry logic and pull it up from the WindowsOffMarketTradeValidator. When only the UI calls are left, we can move toward delegating them to a new class. That new class ends up holding the only UI dependencies.

# Steps

To Push Down Dependency, follow these steps:

+   1. Attempt to build the class that has dependency problems in your test harness.
+   
+   2. Identify which dependencies create problems in the build.
+   
+   3. Create a new subclass with a name that communicates the specific environment of those dependencies.
+   
+   4. Copy the instance variables and methods that contain the bad dependencies into the new subclass, taking care to preserve signatures. Make methods protected or abstract in your original class, and make your original class abstract.