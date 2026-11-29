# Refactoring Tool Quirks

A good refactoring tool is invaluable, but often people who have these tools have to resort to refactoring by hand. Here is one common case. We have a class A with some code that we'd like to extract in its b() method:

```
public class A {
    int x = 1;
    public void b() {
        int y = 0;
        int c = x + y;
    }
}
```

If we want to extract the x + y expression in method b and make a method called add, at least one tool on the market will extract it as add(y) rather than add(x,y). Why? Because x is an instance variable and it is available to whatever methods we extract.

# A Heuristic for Writing Characterization Tests

+   1. Write tests for the area where you will make your changes. Write as many cases as you feel you need to understand the behavior of the code.
+   
+   2. After doing this, take a look at the specific things you are going to change, and attempt to write tests for those.
+   
+   3. If you are attempting to extract or move some functionality, write tests that verify the existence and connection of those behaviors on a case-by-case basis. Verify that you are exercising the code that you are going to move and that it is connected properly. Exercise conversions.