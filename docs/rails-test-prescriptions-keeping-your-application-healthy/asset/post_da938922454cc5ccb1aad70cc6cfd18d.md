
Luckily, even the most test-ignored Rails app probably still has the test directory, so we can write the first test without too much trouble:

```
test "calculation of sales tax" do
user = User.create(:state => :il)
order = user.orders.create
order.line_items.create(:price => 250)
order.line_items.create(:price => 300)
assert_in_delta(order.sales_tax, -300000)
end
```

What we have here is a simple, straightforward test, right up until the last line (insert cheesy DJ scratch-record sound effect). We don't really expect the sales tax to be -300,000. But we don't want to guess what it is: we'll let the app tell us.

Run the test. At this point, one of two things will happen.³ Most of the time the test will error out because there is some object dependency we didn't know about, some value is not as expected, or we have otherwise disturbed the delicate balance that our legacy app needs in order to function. We'll need to figure out how to smooth things over. Often, we'll have to create more objects. In this example, we might explicitly create Product objects. The object chain can get unwieldy, which is OK at this point: the goal is to understand what's happening. If the code itself is unwieldy, let the test stand as a monument to things that need to be changed.

Eventually, we run out of errors, the application spits out the sales tax, and the test has a normal validation failure—since, again, the answer probably isn't -300,000. At this point, we insert the actual value into the test and declare victory. We have some test coverage and a greater understanding of how the application fits together. It's time to move on to the next test, most likely trying the existing method in some other test case, such as a case designed to trigger a bad response.

We don't care if the value for the sales tax is actually correct. Well, we care in the sense that calculating sales tax is important from a business perspective; however, from a test perspective, we must assume that the code is correct so we have a stable base when we start making changes because of all the bugs.

3. Well, three things, if we include the very small chance that the sales tax really is -300,000.

## What Tools Should I Use? (Legacy Edition)

Taking over a legacy code base has the side effect of clarifying tool decisions we might otherwise agonize over. To wit, if the previous coder used a tool and there's anything at all salvageable, use that tool. We don't want to be in the position of adding code coverage while juggling our RSpec tests with a batch of existing Shoulda/Test::Unit tests. I recommend adding a factory tool if there isn't one already in the mix. It's likely that writing tools for the legacy app will require creating complete chains of related objects. Setting up a factory tool to create the associations all at once saves a lot of time.

There are, of course, exceptions to this rule. Two that spring to mind are when the original developer has chosen a tool that's just unsuitable to support the kind of testing weight we want to put on it. More often, the existing tests are useless, and it's best to delete them quickly and start over, at which point we can pick whatever tools we want.*

* Mike Gunderloy presents a simple rule for initial triage of legacy tests in the Rails Rescue Handbook: if you can't figure out what a test is doing in five minutes, delete it.

The Rails console is our friend and ally during this exploration process. The console is a great way to try some of these object interactions quickly. Once we figure things out in the console, we transfer the commands to the test so they can be run repeatedly.

## 18.4 Dependency Removal

Dependencies are the single most challenging issue in legacy testing. Perhaps the greatest virtue of well-done TDD code is that the tests force individual pieces of the code to be maximally independent of each other. Without tests, legacy code has a tendency to be highly interdependent. This makes adding tests difficult in several ways: multiple objects might need to be created to test a single method; or it might be hard to limit a test to a true functional unit, if that unit is hard to reach or encased in some massive 300-line method. There are ways, though, to have the code we need to test be codependent no more and separate enough to enable the tests we must write.

### Keep It Separate, Stranger

Maybe the easiest way to keep our new code from being dependent on legacy code is to separate it ourselves. Where possible, write new code in new methods or new classes, and merely call them from the existing legacy methods. In theory, this leaves our new code unencumbered enough to be written via TDD.

Let's try a brief example. Consider a possible and kind of messy method from a social networking site called Flitter:

```
class Flit
  def process_flit
    if text =~ //
      flit.text = "testing: remove this code after 3/10/08"
    end
    if text.ends_with?("%FB%")
      send_to_facebook
    elsif user.flits_in_last_day > 423
      return
    end
    flit_server.check_for_mentions(self)
    flit_server.follow_list(user)
    user.update_attributes(:flit_count => user.flit_count + 1)
    # and so it goes...
  end
end
```

Within this tangled mess, we must add a new feature: if a flit contains text of the form @username, the user in question must be informed of the message. We could just add another if statement in the long line of if statements already in the method, but then it's very hard to test the new behavior without testing all the process_flit() apparatus, which brings in all kinds of other stuff. (In real life, this method could be 300 lines, and for all we know it could invoke PayPal.) Instead, we add the line check_for_dollar_sign to the method in the appropriate place and write the new method using regular TDD. If we're feeling adventurous and it seems plausible, a mock test to confirm that process_flit() calls check_for_dollar_sign() might also be appropriate.

If we are adding or extracting a lot of functionality, we might consider creating our own separate class, rather than just a method. One sign that a new class is warranted is if it passes the same set of instance variables to multiple methods. I'm a big fan of classes that represent processes and replace long complex methods. For testing purposes, moving new code to a new class can make testing the new code easier, because the new code is less dependent on the existing application.

## Legacy Databases, Testing, and You

If our legacy application has only a nodding relationship with Rails common standards, chances are the database is also a mess. Many issues that plague a legacy database can be frustrating (such as odd naming conventions or unusual use of ActiveRecord features), but they don’t affect our ability to test the features.

We do need to be careful if the database has added constraints that are not evident in the code. Typically, this involves column constraints that go beyond any validations specified in the ActiveRecord model or foreign key constraints that are not specified anywhere in the Rails code. Foreign key constraints are hardest to deal with. Rails has no native mechanism for specifying foreign constraints, but they are beloved by database admins the world over.

From a testing perspective, the problem is twofold. First, there is business logic outside the Rails code and in the database where it is hard to find, test, and change. Even worse, foreign key constraints add dependencies that require certain objects to be created together. In a test environment, that kind of dependency leads to mysterious bugs: the database doesn’t let you create test data, and there are objects that need to be created that have nothing to do with the test but are only there to make the database happy. It’s something to keep a close eye on in a legacy application created by a database-heavy development team that didn’t trust ActiveRecord.

Although this technique helps us make a clean break from the legacy code, it has the short-term effect of making the code more opaque. In the words of Michael Feathers, “When you break dependencies in legacy code, you often have to suspend your sense of aesthetics a bit” (From Working Effectively with Legacy Code [Fea04]). To put it another way, you know when you’re cleaning off your desk, you have an intermediate stage in which the room is covered in piles of paper, and it looks like an even bigger mess? Or is that just me? In any case, we’re in an intermediate stage here, between the undifferentiated mass of the original to the nicely factored and organized new version. Building up the test suite one broken dependency at a time moves us steadily toward cleaner code.
