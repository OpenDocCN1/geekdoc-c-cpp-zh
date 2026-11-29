along the way, and we'll have to deal with them, but in most legacy code, if we make finding and fixing all of the bugs our goal, we'll never finish.

# Characterization Tests

Okay, so we need tests—how do we write them? One way of approaching this is to find out what the software is supposed to do and then write tests based on those ideas. We can try to dig up old requirements documents and project memos, and just sit down and start writing tests. Well, that's one approach, but it isn't a very good one. In nearly every legacy system, what the system does is more important than what it is supposed to do. If we write tests based on our assumption of what the system is supposed to do, we're back to bug finding again. Bug finding is important, but our goal right now is to get tests in place that help us make changes more deterministically.

The tests that we need when we want to preserve behavior are what I call characterization tests. A characterization test is a test that characterizes the actual behavior of a piece of code. There's no “Well, it should do this” or “I think it does that.” The tests document the actual current behavior of the system.

Here is a little algorithm for writing characterization tests:

+   1. Use a piece of code in a test harness.
+   2. Write an assertion that you know will fail.
+   3. Let the failure tell you what the behavior is.
+   4. Change the test so that it expects the behavior that the code produces.
+   5. Repeat.

In the following example, I'm reasonably sure that a PageGenerator is not going to generate the string “fred”:

```
void testGenerator() {
    PageGenerator generator = new PageGenerator();
    assertEquals("fred", generator.generate());
}
```

Run your test and let it fail. When it does, you have found out what the code actually does under that condition. For instance, in the preceding code, a freshly created PageGenerator generates an empty string when its generate method is called: