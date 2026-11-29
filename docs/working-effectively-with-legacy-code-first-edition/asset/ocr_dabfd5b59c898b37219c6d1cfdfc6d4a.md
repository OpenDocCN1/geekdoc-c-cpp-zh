At this point, we get all sorts of compile errors telling us that `AGC_activeframe` and `AGC230_suspendedframe` don't exist, threatening us with terrible consequences. If the build system is sufficiently petulant, it runs things off with an attempt at linking, leaving us with about 10 pages of unresolved link errors. We could get upset, but we expected all of that to happen, didn't we?

To get past all of those errors, we can stop at each one and place `frameForAGC230` in front of each reference that is causing trouble.

```
void AGCController::suspend_frame()
{
    frame_copy(frameForAGC230, AGC230_suspendedframe,
               frameForAGC230, AGC230_activeframe);
    clear(frameForAGC230, AGC230_activeframe);
    flush_frame_buffer();
}
```

When we are done doing that, we have uglier code, but it will all compile and work correctly, so it is a behavior-preserving transformation. Now that we've finished it, we can pass a Frame object through the constructor of the `AGCController` class and get the separation we need to move forward.

> > Referencing a member of a class rather than a simple global is only the first step. Afterward, consider whether you should use *Introduce Static Setter* (372), or parameterize the code using *Parameterize Constructor* (379) or *Parameterize Method* (383).

So, we've introduced a new class by adding global variables to a new class and making them public. Why did we do it this way? After all, we spent some time thinking about what to call the new class and what sorts of methods to place on it. We could have started by creating a fake Frame object that we could delegate to in `AGCController`, and we could have moved all of the logic that uses those variables onto a real Frame class. We could have done that, but it is a lot to attempt all at once. Worse, when we don't have tests in place and we are trying to do the minimal work we need to get tests in place, it is best to leave logic alone as much as possible. We should avoid moving it and try to get separation by putting in seams that allow us to call one method instead of another or access one piece of data rather than another. Later, when we have more tests in place, we can make behavior from one class to another with impunity.

When we've passed the frame into the `AGCController`, we can do a little renaming to make things a little clearer. Here is our ending state for this refactoring:

```
class Frame
{
public:
    enum { BUFFER_SIZE = 256 };
    bool activeBuffer(BUFFER_SIZE);
```