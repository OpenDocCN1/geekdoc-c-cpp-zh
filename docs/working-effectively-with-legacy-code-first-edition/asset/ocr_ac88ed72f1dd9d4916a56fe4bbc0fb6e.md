![](bbox=[0.24, 0.15, 0.87, 0.52])

Figure 20.12 ScheduledJob with extracted classes.

Seeing Responsibilities

The Single Responsibility Principle is still violated at the interface level, but at the implementation level things are a bit better.

How would we solve the problem at the interface level? That’s a bit harder.

The general approach is to see if some of the classes we delegate to can actually be used directly by clients. For instance, if only some clients are interested in running ScheduledJobs, we could refactor toward something like this: