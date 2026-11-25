You don't need to worry about what happens if you've defined the Spork blocks and then run tests without an active Spork server. The blocks just execute on startup, and everything is fine.

Once you have the blocks defined, start a Spork server with the following simple command:

```
$ spork
spork
Using RSpec
Preloading Rails environment
Loading Spork.prefork block...
No server is running
Running specs locally:
Spork is ready and listening on 8989!
```

On the RSpec side, you need to add --drb to the rspec.opts file or add it as a command-line option when you run your specs. RSpec uses the Spork server to get a preloaded process to run, which should start up faster than a normal RSpec session.

Cucumber usage is similar. You can facilitate Spork setup by adding --spork to the command when you generate the initial Cucumber files; the same --drb option causes Cucumber to search for the Spork server.

Spork is handy, but it doesn't actually improve the usage patterns of your CPU during test. If you are using a development machine that has a lot of CPUs or if you are on a network that has a lot of idle processing power at any given time, look at one of several tools that try to run your tests in parallel across multiple cores. We're going to briefly take a look at two representative sample tools, with the understanding that this is a rapidly changing area; no one tool seems to be best for all users (the best tool depends on your situation), and now that you know that tools like this exist, finding the current state of the art should be much easier.

First up is parallel_tests, which you can find at http://github.com/grosser/parallel_tests. The parallel_tests gem supports creating multiple test environments that run parts of your test suite simultaneously. It's a gem, so in Rails 3, you'll need it in your bundler file as gem 'parallel_tests'. Like RSpec, you'll want it in your development and test group.