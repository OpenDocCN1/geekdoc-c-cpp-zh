+   * Resources: Its use of resources (time, memory, files, etc.) are not specified quite as well as we would like.

By "explicit or implicit" we mean that we have to look not just at the formal parameter and the return value, but also on any effects on global variables, iostreams, files, free-store memory allocation, etc. So, what can we do? First of all, such a function is almost certainly too long – or we could have stated its requirements and effects more clearly. Maybe we are talking about a function that is five pages long or uses "helper functions" in complicated and non-obvious ways. You may think that five pages are a lot for a function. It is, but we have seen much, much longer functions than that. Unfortunately, they are not uncommon.

If it is our code and if we had time, we would first of all try to break such a "messy function" up into smaller functions that each come closer to our ideals of a well-specified function and first test those. However, here we will assume that our aim is to test the software – that is, to systematically find as many errors as possible – rather than (just) fixing bugs as we find them.

So, what do we look for? Our job as testers is to find errors. Where are bugs likely to hide? What characterizes code that is likely to contain bugs?

+   * Subtle dependencies on "other code": look for use of global variables, non-const reference arguments, pointers, etc.
+   * Resource management: look for memory management (new and delete), file use, locks, etc.
+   * Look for loops: check end conditions (as for binary_search()).
+   * if-statements and switches (often referred to as "branching"): look for errors in their logic.

Let's look at examples of each.

# 26.3.3.1 Dependencies

Consider this nonsense function:

```
```cpp
int do_dependent(int a, int& b) // messy function
// undisciplined dependencies
{
    int val ;
    cin>>val;
    vec[val] += 10;
    cout <<< a;
    b++;
    return b;
}
```
```