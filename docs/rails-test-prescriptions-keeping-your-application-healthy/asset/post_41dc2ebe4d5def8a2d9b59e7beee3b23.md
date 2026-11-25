
Tests for all your plugins can be run using `rake test:plugins`. Individual test files can also be run just by invoking them from the command line, as in `ruby test/unit/user_test.rb`. (In recent versions of Rails, you may need to adjust your Ruby load path such that the `require test_helper` line at the beginning of the test files finds the test helper file.)

If you are using an IDE such as Eclipse or NetBeans, the IDE should provide a command to run tests within the IDE itself—typically, this will either run the `rake` command line in a console window (NetBeans) or invoke a custom test runner that essentially does the same thing but is prettier (Eclipse, RubyMine). The IDE should also have commands for running an individual test file or an individual test method.

## 2.7 More Info: Getting Data into the Test

Often, testing a feature properly requires data to be created in order to build a meaningful test setup. A reporting feature might best be tested with a number of different data items that fill different columns in a report. Or a social networking feature might require the creation of several users in various relationship permutations for proper testing.

There are a number of ways to conveniently create sample data for tests. Rails core offers an easy-to-use, if somewhat limited, feature called *fixtures*. Generically, a fixture is any predefined set of data used by multiple tests as a baseline. Fixtures in Rails are a core mechanism for defining and using known data in tests. Specifically, every ActiveRecord model gets an associated set of fixture data in `test/fixtures`, where data objects can be specified in YAML format.

Rails fixtures give you a consistent, potentially complex data set that is automatically created before each test. Although fixtures have been part of Rails since the beginning, most of the time I choose to use other tools that use a factory pattern for generating sample data. Although it's true that fixtures have strong limitations and factory creation methods are more flexible and generally lighter weight, we'll focus on fixtures here because they are easy to use and part of Rails core. You will find much more discussion on the why fixture data is less commonly used and what kinds of tools are used instead in Chapter 6, *Creating Model Test Data with Fixtures and Factories*, on page 81.

The directory `test/fixtures` is expected to contain a YAML file for each ActiveRecord model. So, `app/models/user.rb` is attached to `test/fixtures/user.yml`. The fixture files are created automatically by the Rails generators when a model is created. If you create an ActiveRecord model manually, you'll also need to create the associated YAML file. The reverse is also true: if you remove an ActiveRecord file, you need to remove the YAML file. Otherwise, you will be unable to run tests, since Rails will try to load the fixture data into the test database for the missing ActiveRecord class. The data placed in the fixture files is automatically loaded into the test database before each test.

Rails fixtures are described in YAML, which has a strict, nested format; at the top level, each individual model gets a name, followed by a colon. After that, the data for that model is indented, Python-style. Each line starts with the key, followed by a colon, followed by the value, like this:

Download huddle/test/fixtures/projects.yml

```yaml
huddle:
  name: Huddle Project
```

To start a new model, outdent back to the left edge and start again with a name for the model. Those top-level names, such as `huddle` in the previous file, have no particular meaning in Rails beyond being an identifier to that particular fixture within the test environment. The keys in the YAML file must be columns in the database table for that model (meaning that they can't be arbitrary methods in the Ruby code the way they can when calling `new()` or `create()`).

Once this code is in the YAML file, then an object is generated from it, is loaded into the database before every test, and is by default accessible anywhere, in any test, using the method call `projects(:huddle)`.

Here's some sample fixture data for a status report class we'll use in a later example:

Download huddle/test/fixtures/status_reports.yml

```yaml
ben_tue:
  project: huddle
  user: ben
  yesterday: Worked on Huddle UI
  today: Doing some testing
  status_date: 2009-01-06
ben_wed:
  project: huddle
  user: ben
  yesterday: Did Some Testing
  today: More Testing
  status_date: 2009-01-07
```

5. Fixture data can also be loaded into the development database using the `rake db:load:fixtures` task.

6. There's more to YAML syntax, of course, but there's no need to go beyond the basics here.

7. Well...it's a little more complicated than that. See Section 6.2, Loading Fixture Data, on page 84 for more.

There are a couple of things to note about the fixtures. We do not need to specify an id for each fixture; Rails automatically generates one for us. Also, when I said that all the keys had to be database columns, that wasn't strictly true; they can also be associations. If the key is an association, the value represents the name of a fixture in the related table (or a comma-separated list of fixture names for a one-to-many relationship). If we do specify an id in the YAML file, the nifty auto-association feature will not work. Also, as you can see here, dates are automatically converted from string representations.

Fixture files are interpreted by Rails as ERb, so you can loop or dynamically generate data with the full power of Ruby. Also, when copying and pasting YAML data into a text file, remember that YAML files require a specific whitespace layout: the outdented fixture names need to be in the leftmost column of the line. Give fixtures meaningful names; it'll help later. (The Rails default names are a pain in the neck to keep straight.)

Although fixtures have many wonderful qualities—they're always available, relatively easy to set up, and consistent across all tests—they can also be kind of brittle. For example, if you are testing a reporting function, the results you are expecting are sensitively dependent on the makeup of the data in the fixtures. This dependency can cause at least two serious problems. First, if there's a lot of data in the fixtures, the results you are testing against can easily become opaque and hard to verify. Second, if anybody ever adds more data to the fixture, it can easily break all the reporting tests—a bit of a momentum-killer. As such, a number of alternatives for fixtures have been developed that make it easier to define test data specific to individual tests. We'll cover those in Section 6.4, Using Factories to Fix Fixtures, on page 86.

8. All this fancy id mapping is a Rails 2.0 and up feature. Before, we had to track the id values manually—which was a total pain for many-to-many join tables.

## 2.8 Beyond the Basics

Test::Unit and Rails combine to provide a common set of testing tools that are always available from any Rails application. If you've used other frameworks, particularly from a few years back, you may remember that setting up a group of tests into test cases and test suites was always something of a pain. Not so in Rails, where the design goal is to reduce unnecessary duplication of effort, especially when creating tests. Rails provides standard ways to define tests, a standard location for each test, a way to add data into the test, and easy ways to run the tests in different combinations.

With this introduction to the basic core of Rails testing in hand, it's time to see a more detailed example. Over the next two chapters, we'll take an almost new Rails application and add new features to it using a test-driven approach.

## Chapter 3

### Writing Your First Tests

You have a problem. You are the team leader for a development team that is distributed across multiple locations. As an agile development team, your project has a daily stand-up meeting, sometimes called a *scrum*, where everybody briefly describes what they did yesterday, what they plan on doing today, and if anything is blocking them from getting their work done.

However, since your team is geographically distributed, you need to do these scrums via email. That’s not the worst thing ever, but it does lead to annoying email threads, and I think we can all do better with a little web application magic. Let’s create an application called Huddle, which will support entering and viewing these daily status messages.

Since you are a Rails developer who wants to use test-driven methods, the first thing you should ask is, “What do I test?” Test-driven developers start an application by writing tests. In that spirit, we’re going to initiate our tour of Rails testing by writing lots of tests. Specifically, we’re going to walk through the first few test-driven feature cycles of the Huddle application to give you the feel of Test-Driven Development (TDD) using Rails.

We’ll use a hands-on approach and walk through the specifics of how to write your first tests. We’ll talk about how the practice of working “test first” improves development, but more importantly, we’ll show what working in a test-driven style looks like. This chapter uses the testing tools that are available in core Rails and will be limited to common Rails tasks such as creating and submitting a web form. At the end of this chapter, you should have a good sense of how TDD development
