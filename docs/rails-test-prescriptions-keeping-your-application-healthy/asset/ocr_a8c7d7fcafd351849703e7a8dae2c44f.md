ment can be a class, in which case a new instance of that class is created and used for the assertion.

# 11.5 Shoulda One-Liners

Shoulda is famous for its one-line test matchers, which are powerful tests that can be expressed in a single line. In most cases, these tests are designed to be placed inside contexts or the top-level class, not inside should() tests. The tests then validate certain conditions based on the context setup.

Shoulda defines specific one-liners for ActionController, ActionMailer, ActionView, ActiveRecord, and ActionMailer. In earlier versions of Shoulda, these tests were effectively class methods that started with should_. Over time, however, the Shoulda team switched to a more RSpec-like matcher structure, in which the tests are methods that can be used after the more generic should or should_not methods, as in the following ActiveRecord test:

```
class CalendarTest < Test::Unit::TestCase
  should have_many(:tasks)
end
```

Notice that the call in line 2 is not inside a context or test. Instead, it generates a test that contains one assertion, namely, that the Calendar class has a Rails has_many association with the Task class.

Also, every method that can be called after should can also be called after the method should_not, which reverses the effect of the method: should_not have_many(:tasks) passes if the class does not have the association. Rather than take arguments, many of the matchers have further methods that can be chained after them to produce the same effect. If you’re familiar with RSpec, you’ll recognize these features from the RSpec syntax. (Those of you who are not familiar with RSpec will be after reading the next chapter.) In fact, it’s an important feature of the Shoulda matchers that they are fully compatible for inclusion in RSpec specifications.

# Action Controller Macros

The ActionController methods are generally designed to be used inside a context that makes a controller call in its setup, and they validate common side effects of controller actions. The following code sample