# What's in a Name, Part One

Tests for Rails models are usually referred to as *unit tests*, but as much as I hate being pedantic and technical, I prefer to call them *model tests*. (Who am I kidding, I *love* being pedantic and technical.) My basic problem is that *unit test* has a specific meaning that, depending on how you look at it, either includes Rails functional tests or doesn’t include either kind of test. (Jay Fields, for example, argues that Rails model tests aren’t really unit tests because they require an external database.) Personally, I find it less confusing to use *unit test* as a generic term for all developer testing and *model tests* for tests that actually validate Rails models.

tests to make them Rails model tests (as we’ll see in Chapter 8, *Testing Controllers with Functional Tests*, on page 128, controller tests have even more additions):

+   - The ability to load data from fixtures before each test.
+   - The Shoulda and RSpec-inspired test syntax: `test "do something" do`.
+   - Multiple setup and teardown block syntax, discussed in further detail in Section 2.3, *Setup and Teardown*, on page 29.
+   - The `assert_difference()` and `assert_no_difference()` methods.
+   - The `assert_valid()` test, which verifies that an ActiveRecord model is—wait for it—valid according to the rules of that model.
+   - A couple of little-known database helper methods that you can gain access to by making your test case a subclass of `ActiveRecord::TestCase`: `assert_date_from_db()`, `assert_sql()`, `assert_queries()`, and `assert_no_queries()`. These are used internally by the Rails core test system and don’t seem have a lot of value outside core.
+   - The `test/test_helper.rb`, required by all Rails-generated model tests and part of your application, injects some additional methods into `ActiveSupport::TestCase`.[^2] This is a good place to put common setup and assertion methods needed by all tests.

[^2]: Before Rails 2.2, the injects were into `Test::Unit::TestCase`, even in Rails 2.1, where `ActiveSupport::TestCase` was already being used by the model tests.