From this point on, execution behaves precisely like before. The statements that initialize `a` and `b` run, filling them with valid data. Eventually, `Method1` completes and returns, and the frame for `Method1`, including its local variables and parameter, is removed from the stack. Execution resumes back where it came from in `Main`.

# Return Values

You could imagine doing a similar thing with return values, making a spot for the return value on the stack, having the called method populate it before returning, and then allowing the calling method access to it temporarily as the method returns.

On paper, that approach would work, but reality is messier. There are many optimizations and tricks that typically allow the return value to sidestep the stack entirely. (And these optimizations are part of why methods can have many parameters but only a single return value.)

# FIXED-SIZE STACK FRAMES

The stack-based approach follows the rule that you must free up memory for reuse when you are done with it. All stack memory is either reserved for a method we will eventually return to, or it is available for use. As methods are called, the line advances and space is reserved for it. As methods return, the line retreats, leaving the memory available for reuse.

This approach makes it fast to determine if a specific spot in memory is in use. We can simply check if it is above or below the magic line. Cleaning up a frame for a method with 100 parameters is just as fast as cleaning up a frame with none.

There's a catch, though. This approach works best if stack frames are predictable in size. It is okay for different methods to create frames of different sizes, but it is more efficient if each method will always have a known, fixed size. That means we need to know exactly how many bytes to reserve for a method ahead of time. Most of the types we have discussed won't be a problem. For example, an `int` variable will always take up exactly 4 bytes.

But there are two types that we have encountered that will be problematic—arrays and strings—with more to come. These types have unpredictable sizes. They depend on how long the array or `string` is. For these, we lose our ability to use the stack efficiently.

We could develop a scheme to allow stacks to deal with ever-changing sizes, but instead of doing that, C# uses a different approach for things of this nature and let the stack use predictable sizes for stack frames. This different approach is called a heap and is the subject of the next section.

# THE HEAP

When we need memory that can be created in arbitrary sizes, we ditch the stack and find another spot. This other spot is called the _heap_. The heap is not as structured as the stack. It is a random assortment of various allocated data with no rigid organizational patterns, hence the name. In truth, there is a lot of organization to the heap; it is just not randomness. But in comparison to the stack, it is less organized. Consider this simple example:

```
int x = 3;
string a = "Hello";
```