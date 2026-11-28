# Q60. Which Timer class should I use and when?

Timers are used when a piece of code needs to be executed on a regular interval or after a certain amount of time. However, there are many different timer classes available in the .NET framework. Each one of them has different features and is useful in different scenarios.

The most basic one is the Timer class in the System.Threading namespace. It can be configured to invoke a single callback delegate after a specified amount of time. All of its configuration values are provided as constructor parameters:

+   - the callback delegate to invoke,
+   - the state to pass into the callback delegate,
+   - the delay before the first invocation in milliseconds, and
+   - the interval between subsequent invocations in milliseconds.