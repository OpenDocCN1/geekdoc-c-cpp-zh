
Putting aside that there are a jillion ways the view code could pass the letter of this test and violate the spirit, here's the basic structure of a passing view, in `app/views/projects/show.html.erb`:

```erb
<h2>Status Reports for <%= @project.name %></h2>
<% @reports.each do |date| %>
  <div id="<%= date.to_s(:db) %>">
    <h3>Reports for <%= date.to_s(:long) %></h3>
    <% @reports[date].each do |report| %>
      <div id="<%= dom_id(report) %>">
        Yesterday I: <%= report.yesterday %>
        Today I will: <%= report.today %>
      </div>
    <% end %>
  </div>
<% end %>
```

This gives the view a div for each date and a nested div for each individual report.

## 4.3 So Far, So Good

At this point, we've completed our initial walk-through of Rails test-driven development. You should be able to add tests to a Rails application; use fixture data; test your controllers, models, and views; and have a feel for how the TDD quick test/code feedback loop works in practice.

The rest of the book is divided up based on what part of the application is under test. Part II deals with testing ActiveRecord models, getting data into your tests via fixtures and factories, and other data-related topics. Part III discusses testing controllers, views, and helpers, each of which has some special mechanisms to make the process easier.

The big third-party test frameworks, Shoulda and RSpec, are discussed in Part IV, while Part V covers integration testing, both using Rails itself and using external tools such as Webrat and Cucumber. Finally, Part VI talks about how to evaluate and improve your tests, using coverage testing, managing performance, and troubleshooting.

## Part II

## Testing Application Data

## Chapter 5

### Testing Models with Rails Unit Tests

The overwhelming majority of data in a typical Rails application is accessed via ActiveRecord objects that connect to a SQL database. These objects are tested using *model tests*. Model tests, which core Rails calls *unit tests*, are the most basic level of the Rails testing functionality, by which I mean they are the closest to Ruby's `Test::Unit` and the foundation on which the test structures for controllers and views are built. Model tests in Rails are just `Test::Unit` plus the ability to set up data in fixtures; the block syntax for describing setup, teardown, and tests; and a couple of additional assertion methods. Model tests that you write are placed in the `test/unit` directory.<sup>1</sup> We're starting our tour of the Rails stack with model tests because model tests have the fewest dependencies on Rails-specific features and are usually the easiest place to start testing your application. Later, we'll move forward to controller testing, view testing, integration testing, and other Rails tools.

### 5.1 What's Available in a Model Test

Rails model tests are subclasses of `ActiveSupport::TestCase`, which is a subclass of the core Ruby `Test::Unit::TestCase`. Model tests also include a couple of modules from the Rails core mixed in to provide additional functionality. All told, the following functionality is added to Ruby unit tests to make them Rails model tests (as we'll see in Chapter 8, *Testing Controllers with Functional Tests*, on page 128, controller tests have even more additions):

- The ability to load data from fixtures before each test.
- The Shoulda and RSpec-inspired test syntax: `test "do something" do`.
- Multiple setup and teardown block syntax, discussed in further detail in Section 2.3, *Setup and Teardown*, on page 29.
- The `assert_difference()` and `assert_no_difference()` methods.
- The `assert_valid()` test, which verifies that an ActiveRecord model is—wait for it—valid according to the rules of that model.
- A couple of little-known database helper methods that you can gain access to by making your test case a subclass of `ActiveRecord::TestCase`: `assert_date_from_db()`, `assert_sql()`, `assert_queries()`, and `assert_no_queries()`. These are used internally by the Rails core test system and don't seem have a lot of value outside core.
- The `test/test_helper.rb`, required by all Rails-generated model tests and part of your application, injects some additional methods into `ActiveSupport::TestCase`.[^2] This is a good place to put common setup and assertion methods needed by all tests.

[^1]: While I'm here, does it bother anybody else that `app/controllers` and `app/models` are plural, while `test/functional` and `test/unit` are singular?

[^2]: Before Rails 2.2, the injects were into `Test::Unit::TestCase`, even in Rails 2.1, where `ActiveSupport::TestCase` was already being used by the model tests.

### What's in a Name, Part One

Tests for Rails models are usually referred to as *unit tests*, but as much as I hate being pedantic and technical, I prefer to call them *model tests*. (Who am I kidding, I *love* being pedantic and technical.) My basic problem is that *unit test* has a specific meaning that, depending on how you look at it, either includes Rails functional tests or doesn't include either kind of test. (Jay Fields, for example, argues that Rails model tests aren't really unit tests because they require an external database.) Personally, I find it less confusing to use *unit test* as a generic term for all developer testing and *model tests* for tests that actually validate Rails models.

### 5.2 What to Test in a Model Test

Models. Next question?

### 5.3 OK, Funny Man, What Is a Good Model Test Class?

The goal is to have each model's individual test file cover pretty much 100 percent of the code in that model. Other models or controller tests will probably incidentally touch code in the model, but that's not a replacement for effective tests for a particular model in its own test file. Tests should be as close as possible to the code being described.

You don't need to write a separate test for the existence of relationships like belongs_to or has_many—Rails tests those features thoroughly, and if you don't have a relationship you expect, you'll get failures all over the place.[^3] The existence of the relationship should be driven by a test that needs the relationship in order to deliver functionality. You should write tests to cover validations in order to ensure that the difference between a valid and invalid object is what you expect. Named scopes are somewhere between relationships and methods. Simple named scopes can probably be treated like relationships, but anything complicated—with a lambda block, for example—should probably be tested. More on that in Section 5.5, Testing Active Record Finders, on page 77.

How many tests do you need? The strict test-driven answer is that all new logic should be driven by a failing test, and conversely, each new test should fail and trigger a new piece of code logic. A typical progression looks something like this (if you keep your methods smaller and simpler, you'll tend to need fewer tests for each method):

- One test of the normal, happy-path case.
- One test for each alternate branch through the code. Refactoring here often causes the method to be split into multiple smaller methods.
- At least one test for known error cases, such as being passed nil arguments, as needed.[^4] My position, which is perhaps a little cranky, is that you should include this only if you either really need the error case to do something specific or have reason to doubt that an expected error case is really being treated as an error.

[^3]: Brian Hogan pointed out in review—I paraphrase here—that this may be an overly optimistic view of the stability of Rails core. True enough. The place to catch that is probably at the integration test level.
[^4]: I'm tempted to go on a rant about programmers putting too much error-checking in their code, but this really isn't the place.

Keep each individual test small. In many cases, you only need to create a single model object for a unit test. You may find it helpful to list out all the cases you want to test before you start writing the tests. That's fine, but you still want to write and pass the tests one at a time.

If a single call to the method causes multiple changes in the model, it's fine to have all the assertions in a single test; you don't have to be a purist about keeping only a single assertion in a test method. In this example from a tracking system, marking a story complete triggers several different changes in the method. It can be awkward and hard to follow to have each of these assertions in a different method. Here's an example:

```ruby
test "mark a story complete" do
  story = stories(:incomplete)
  assert_difference "story.task_logs.count", 1 do
    story.complete!(users(:quentinn))
  end
  assert story.completed?
  assert !story.blocked?
  assert_equal(Date.today.to_s(:db), story.end_date)
  assert_equal("completed", story.most_recent_log.end_state)
end
```

By contrast, here's the one assertion per test version:

```ruby
test "mark a story complete and add a task log" do
  assert_difference "story.task_logs.count", 1 do
    stories(:incomplete).complete!(users(:quentinn))
  end
end


test "mark a story complete and the story should be completed" do
  story = stories(:incomplete)
  story.complete!
  assert story.completed?
end
```

And so on. To be fair, the one-at-a-time tests are verbose because I'm using only core Rails methods. With *contexts* and a couple of other tricks, these tests can be written more compactly (see Section 11.1, *Contexts*, on page 170 and Section 11.7, *Single-Line Test Tools*, on page 183. RSpec also has similar features described in Chapter 12,
