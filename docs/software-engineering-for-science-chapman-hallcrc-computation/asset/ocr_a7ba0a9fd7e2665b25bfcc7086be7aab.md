Let $I = \{I_1, I_2, ..., I_q\}$ be a set of $q$ input arguments of a user-callable routine. For example, $I_q$ can be the dimension $n$ of the linear system. The test program is structured as follows:

```
For each $I_1 \in$ set of valid values {
    For each $I_2 \in$ set of valid values {
        ...
        For each $I_q \in$ set of valid values {
            For each matrix type {
                1. Generate the input matrix A and right-hand side b;
                2. Call a user-callable routine with input values
                   \(\{I_1, I_2, ..., I_q\}\);
                3. Compute the test metrics;
                4. Check whether each metric is smaller than a
                   prescribed threshold;
            }
        }
        ...
    }
}
...
```

With this nested loop setup, the users can perform “exhaustive” testing of a large number of input parameter configurations at installation time, running over 10,000 tests in only a few minutes.

# ## 4.6.4 Use of Test Harnesses

If one deals with a very large software code, the use of a test harness or automated test framework is essential to be able to actually set up and run the tests as well as to evaluate the test results efficiently. With a test harness, it is also possible to execute logical subsets of tests in different situations, such as pre-push, or nightly, using a single command.

Executing a test harness in an automated fashion is critical for CSE software projects with long running test suites, such as nightly or weekly, or for projects that support a variety of platforms. Increasingly, this is the case for most CSE software projects. A very basic approach to automated testing is to use a crontab on a specific machine to execute a specified command at a specified time. Newer tools allow centralized servers to execute tests on multiple platforms, and assist in load balancing and scheduling on available test resources. The test execution can be triggered by time, an event (such as a repository modification), or a manual request by a developer.

There are three common ways to report test results. The simplest approach, appropriate for developers executing pre-push testing, is to output the test results to the screen. Support for this kind of output is typically built into the test harness. A slightly more sophisticated way to report test results is to send an email to a mail list. Often the contents of the email are captured from