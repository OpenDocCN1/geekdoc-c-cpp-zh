+   6. Write the setter to access the associative reference:
+   - (void)setMyAssociativeReference:(id)myAssociativeReference {
+    objc_setAssociatedObject(self, myARKKey, myAssociativeReference,
+    OBJC_ASSOCIATION_RETAIN);
+   }

+   7. In a method that is called at startup, set the property to a value. You can add this code to application:didFinishLaunchingWithOptions:.
+   NSString *testString = @"Test";
+   self.myAssociativeReference = testString;

+   8. Retrieve the value into another variable:
+   NSString *testString2 = self.myAssociativeReference;

+   9. Set a breakpoint and follow how the property value is set and then retrieved. Your accessors are using the associative reference, but the code looks as if it were referencing a property based on an instance variable. You can see the results in Figure 19.1.

![](bbox=[0.05, 0.46, 0.86, 0.85])

FIGURE 19.1 Test the associative reference.