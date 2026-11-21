point might be inappropriate for your application. The easy way to discover the first is to use the code until it fails to compile; that day may never come. The only way to discover the second is by running empirical tests to measure your code's performance the way it uses vector<bool>. In many cases, the performance difference compared to something like vector<int>, if there is one, may well be negligible.

If you are being affected by vector<bool>'s noncontainerness, or if the measured performance difference is not negligible in your environment and the difference is material in your application, then don't use vector<bool>. You might at first think of using a vector<char> or vector<int> instead (that is, store a bool as a char or an int), and use casts when setting values in the container, but that's tedious. A superior workaround is to use a deque<bool>; it's a far simpler solution, and ties in with the advice about deque given in Item 7.

In summary:

+   1. vector<bool> is not a container.

+   2. vector<bool> attempts to illustrate how to write standard-conforming proxied containers that do extra work invisibly under the covers. Unfortunately, that's not a sound idea, because although a proxied collection can be an important and useful tool, by definition it must violate the standard's container requirements and therefore can never be a conforming container (see #1).

Corollary: Go ahead and write proxied collections, but don't attempt to write ones that still meet the standard's container or sequence requirements. First, it's not possible. Second, the main reason for collections to conform to the standard container requirements is to be used with the standard algorithms, yet the standard algorithms are typically inappropriate for proxied containers because proxied containers have different performance characteristics than do plain-and-in-memory containers.

+   3. vector<bool>'s name is a trifle misleading because the things inside aren't even standard bools. A standard bool is at least as big as a char so that it can be used "normally." So, in fact, vector<bool> does not even really store bools, despite the name.

+   4. vector<bool> forces a specific optimization on all users by enshrining it in the standard. That's probably not a good idea, even if the actual performance overhead turns out to be negligible for a given compiler for most applications; different users have different requirements.

A last word of advice: Optimize wisely. Never succumb to the temptation to perform premature optimizations until you have empirical evidence that the optimization is beneficial in your situation.