Setup, teardown, and assertions all get some special structure from the testing framework. Let's talk about assertions first. The vanilla Test::Unit defines about twenty different methods that assert the presence or absence of a particular state. From a programmer perspective, the simplest of these methods is the plain assert() method, which takes a boolean argument. If the argument is true, the assertion passes; if the argument is false, the assertion fails, and the current test stops execution at that point. Normally, you'd have an expression evaluating to a boolean as the argument to assert(), as in this example verifying how long a man's legs should be:

```
test "ask abe the length of a man's legs" do
  @user = User.new
  assert (User.leg.length == "long enough to reach the ground")
end
```

I'll mention this once here, and you can apply it to all the assertions discussed in the next few pages: assert() and all the other Test::Unit assertion methods take an optional last argument with a string message to be displayed on failure. In most cases, the default message and the resulting stack trace are plenty good enough to diagnose failures, so the messages are rarely used.

From a user perspective, the simplest method is assert(), but inside the Test::Unit code, almost everything is built on top of assert_block(), which takes a no-argument block and passes if the block evaluates to true.

```
test "ask abe the length of a man's legs" do
  @user = User.new
  assert_block { @user.leg.length == "long enough to reach the ground" }
end
```

The most commonly used assertion is assert_equal(), which takes two arguments: an expected value and the actual calculated value. The method passes if the two arguments are equal using Ruby's == operator.

```
test "ask abe the length of a man's legs" do
  @user = User.new
  assert_equal "long enough to reach the ground", @user.leg.length
end
```

Although it is functionally irrelevant which order the arguments come in, the error message that you will receive on failure assumes that the first argument is the expected value and the second argument is the actual calculated value. Mixing up the two will cause confusion when you are trying to track down a failed test. You can negate this assertion with the converse method assert_not_equal().