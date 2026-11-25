
completely arbitrary hash argument as the last argument. For example, a spec definition might read like this:

```
it "does something cool", :cool => true do
  "Your Spec Here"
end
```

In RSpec 2.0, there's no way to use these properties from the command line—the feature is planned for a later release, after some feedback on how people might use the metadata has been received. However, you can go into the spec_helper method and filter a test run based on this data. Inside the RSpec.configure block, you need a line like one of these two:

```
c.filter_run :cool => true
c.filter_run_excluding :cool => true
```

Using filter_run() causes only specs or contexts with metadata matching the key/value argument to run. Conversely, filter_run_excluding() runs all the specs except those that match the key/value argument. The value argument of the key/value pair can be a lambda instead of a static value, which allows you to filter based on runtime environment information.⁸

8. Thanks to David Chelimsky (http://blog.davidchelimsky.net/2010/09/14/filtering-examples-in-rspec-2/) and Nathan Van der Auwera (http://www.dbix.net/?p=283) for blog discussions of this feature.

Although the lack of command-line support makes this feature a little awkward to use, there are two things you can do to help. One is the run_all_when_everything_filtered attribute, which, like it says on the label, changes RSpec's behavior so that if the described filter blocks every test, RSpec will run all the tests instead. In other words, you could do something like this:

```
c.filter_run :in_progress => true
c.run_all_when_everything_filtered = true
```

Now, if there are specs tagged as in_progress, those specs will be run. But if there are no such tags, all specs are filtered, and per the second line, RSpec then runs all the tests. This keeps you from having to continuously change the RSpec config just to have some focused testing.

You can also simulate command-line support by making the filter use the value of an environment variable that you might set at the command line.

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

- If you follow the filename with a colon and a line number, then only the feature at that line is run. You can use multiple line numbers, as in cucumber login.feature:12:35.
- Cucumber allows you to annotate tests with tags, as described earlier in Section 15.7, Annotating Cucumber Features with Tags, on page 252. That section also shows how to invoke tags from the command line and the special status of the @wip tag.
- You can instruct Cucumber to make a list of failing specs for the purpose of only rerunning those specs the next time around. The command-line magic for this is a little arcane, since the output of failing tests needed to manage this feature is considered a format. So, the command is cucumber -format rerun --out rerun.txt, but the filename at the end is arbitrary. After that test runs, you can use cucumber @rerun.txt to pick up the failed test information and run only those tests. The Rake task rake cucumber:rerun is a shortcut for this behavior.

### 19.3 Using Autotest

Autotest is a very simple tool that will, if you are like me, quickly become indispensable. It’s something of a bridge between the focused setups discussed earlier and the alternate test background runners discussed next. When you run autotest, it will execute all your tests. After that, it runs in the background. When you save a file, the tests associated with that file are rerun. If you have a failing test or tests, those tests will be rerun first, and when the failing tests pass, the entire test suite will be reexecuted to confirm that all your tests pass again.

In Rails 3, Autotest goes in the test group of your Bundler gem file:

```
gem 'autotest'
```

If you are not using RSpec, you may also need the autotest-rails gem in your bundler file. Whether you are running Test::Unit or RSpec, start it off by running autotest from the command line in the root directory of your Rails application.9 Autotest will run all your tests from your test or spec directory. At one point, Autotest ran the tests in a random order by default, but that does not seem to be the default behavior anymore.

9. In RSpec 1.x, the command is `autospec`.

After the tests run, Autotest waits. When you save a file, if Autotest can determine which tests are associated with the file, Autotest will run those tests. For a controller, it runs the associated functional test; for a model, it runs the associated unit test. A change to a test file runs that test. A change to a fixture file will also trigger the associated test file for that model. Edits in the config or test_helper.rb files trigger the entire suite, and a change to the application helper also generally triggers a lot of tests. Edits elsewhere in the system, such as helper files or files in odd directories, may be ignored, but you can configure Autotest to map arbitrary files to tests—more on that in a moment.

If you have a failing test, Autotest's behavior changes slightly. The failure message and stack trace of all failing tests appears at the end of the Autotest run. After that, if you change any of the files associated with the failing tests, Autotest runs the failing tests first. If the tests still fail, Autotest stops. If you change files not associated with a failing test, Autotest runs the test associated with the change and then tries the failing tests again. Any newly failing tests are added to the list of failing tests. In any case, if a run makes all previously failing tests pass, Autotest automatically runs the entire test suite to ensure that there have been no regressions, although this behavior can be turned off by starting Autotest with the option -c.

At any time, you can hit Ctrl-C to cause Autotest to reset the list of currently failing tests and rerun the entire test suite from scratch. Hitting Ctrl-C twice in succession quits Autotest.

Here's where Autotest excels. If you are running something like a regular TDD, you'll write a new test that will fail, and Autotest will continually rerun that test every time you save until the test passes. At the simplest level, this removes the need to continually invoke the tests in your IDE or command line. More helpfully, limiting the test suite to the few failing tests leads to faster test runs and quicker feedback to your actual code.

### Autotest on the Mac

Autotest does its magic by polling the operating system for file changes. The downside is that it can be somewhat processor-intensive, even when idling. If you are using Mac OS X 10.5 or newer, you can use the OS X FSEvent library to allow Autotest to receive notifications of file changes rather than polling. Naturally, this is much less processor-intensive. To use this, you need to install the autotest-fsevent gem. Then, in your .autotest file, add the line require 'autotest/fsevent'. The fsevent line must be last in the file.

A little more subtly, it makes it easier to inspect what's happening in the code. I'm not really one for the Rails debugger, preferring the humble print statement for determining what's happening. The huge advantage of running only one or two tests when in failure mode is that you can throw your print statements anywhere in the app with impunity, knowing that you'll see the relevant output only. I've been known to add a print statement deep in Rails core when I need to find out what's going on, and it all works pretty darn smoothly with Autotest (you can get the same effect in other IDEs, but Autotest works nicely).

There are a number of plugins and hooks that you can use to customize Autotest's behavior. Autotest looks for a file named .autotest either in your user home directory or in your project's root directory.

If you'd like Autotest to exhibit some custom behavior, add your own event-handling blocks. The basic form is this:

```
Autotest.add_hook :waiting do
  puts
  puts " # Waiting since #{Time.now.strftime "%Y-%m-%d %H:%M:%S"}"
  puts
end
```

The previous is actually the autotest/timestamp.rb plugin, which you can find in the ZenTest directory in your very own Ruby Gems directory. The symbol :waiting in line 1 is the actual hook, and the block is run at a time indicated by the hook. In this case, when Autotest goes into waiting mode, it adds a timestamp to your console output, which is helpful in telling you that Autotest is actually done for the moment.
