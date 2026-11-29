but it depends upon how much risk is involved. When errors are a big deal, and they usually are, it pays to be conservative.

> When you break dependencies in legacy code, you often have to suspend your sense of aesthetics a bit. Some dependencies break cleanly; others end up looking less than ideal from a design point of view. They are like the incision points in surgery: There might be a scar left in your code after your work, but everything beneath it can get better.

If later you can cover code around the point where you broke the dependencies, you can heal that scar, too.

# The Legacy Code Change Algorithm

When you have to make a change in a legacy code base, here is an algorithm you can use.

+   1. Identify change points.
+   2. Find test points.
+   3. Break dependencies.
+   4. Write tests.
+   5. Make changes and refactor.

The day-to-day goal in legacy code is to make changes, but not just any changes. We want to make functional changes that deliver value while bringing more of the system under test. At the end of each programming episode, we should be able to point not only to code that provides some new feature, but also its tests. Over time, tested areas of the code base surface like islands rising out of the ocean. Work in these islands becomes much easier. Over time, the islands become large landmasses. Eventually, you'll be able to work in continents of test-covered code.

Let's look at each of these steps and how his book will help you with them.

# Identify Change Points

The places where you need to make your changes depend sensitively on your architecture. If you don't know your design well enough to feel that you are making changes in the right place, take a look at Chapter 16, I Don't Understand the Code Well Enough to Change It, and Chapter 17, My Application Has No Structure.