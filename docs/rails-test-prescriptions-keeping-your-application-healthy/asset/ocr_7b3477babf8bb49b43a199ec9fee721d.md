```
if ENV["FOCUS_TESTS"]
  c.filter_run :in_progress => true
end
```

That can then be invoked from the command line like this:

```
spec FOCUS_TESTS=true
```

Cucumber also has command-line mechanisms for limiting the features executed in a Cucumber run. The cucumber command takes a file or a directory as its main argument. This can be augmented.

+   • If you follow the filename with a colon and a line number, then only the feature at that line is run. You can use multiple line numbers, as in cucumber login.feature:12:35.

+   • Cucumber allows you to annotate tests with tags, as described earlier in Section 15.7, Annotating Cucumber Features with Tags, on page 252. That section also shows how to invoke tags from the command line and the special status of the @wip tag.

+   • You can instruct Cucumber to make a list of failing specs for the purpose of only rerunning those specs the next time around. The command-line magic for this is a little arcane, since the output of failing tests needed to manage this feature is considered a format. So, the command is cucumber -format rerun --out rerun.txt, but the filename at the end is arbitrary. After that test runs, you can use cucumber @rerun.txt to pick up the failed test information and run only those tests. The Rake task rake cucumber:rerun is a shortcut for this behavior.

# 19.3 Using Autotest

Autotest is a very simple tool that will, if you are like me, quickly become indispensable. It’s something of a bridge between the focused setups discussed earlier and the alternate test background runners discussed next. When you run autotest, it will execute all your tests. After that, it runs in the background. When you save a file, the tests associated with that file are rerun. If you have a failing test or tests, those tests will be rerun first, and when the failing tests pass, the entire test suite will be reexecuted to confirm that all your tests pass again.

In Rails 3, Autotest goes in the test group of your Bundler gem file:

```
gem 'autotest'
```