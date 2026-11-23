you get a form like the one shown in Figure 9-5.
As messages are sent to the message queue, they appear under the
appropriate queue in Server Explorer. Clicking the message displays
its contents in the Properties window.

# Performance Counters

One of the most common things developers forget to consider when
building an application is how it will be maintained and managed. For
example, consider an application that was installed a year ago and has
been operating without any issues. All of a sudden, requests start
taking an unacceptable amount of time. It is clear that the application
is not behaving correctly, but there is no way to determine the cause of
the misbehavior. One strategy to identify where the performance
issues are (or to see them coming before they become a problem) is to
use performance counters. Windows has many built-in performance
counters that you can use to monitor operating system activity, and a
lot of third-party software also installs performance counters so
administrators can identify any rogue behavior.
The Performance Counters node in the Server Explorer tree, expanded
in Figure 9-6, has two primary functions. First, it enables you to view
and retrieve information about the currently installed counters. You
can also create new performance counters, as well as edit or delete
existing counters. Under the Performance Counters node is a list of
categories and under those is a list of counters.