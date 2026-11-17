error handling and proper real-world testing need to happen. Unfortunately, there may be a few errors that may still creep in; for this reason, monitoring error rates is critical. Some error rates that can be tested for include the number of unhandled and logged errors from an application, the number of all exceptions that have been thrown, the number of Web requests that ended in an error, and hidden or swallowed application exceptions. For more information on swallowed exceptions, refer to the References section at the end of this chapter.

+   • Memory: Most programming languages allocate memory differently; understanding how and when the developer's chosen language both allocates and cleans up memory is critical to scaling.

# Disadvantages of performance tuning

It may seem strange to see the heading of this section: Disadvantages of performance tuning. Obviously, performance tuning is a great and necessary skill to have; what could the cons or disadvantages even be? The following are a few disadvantages:

+   • Compulsive tuning disorder: This happens when the developer or team constantly tweaks the application to perform better and better, even when it is already optimal. It is quite easy to fall into this trap, especially for inexperienced developers.

+   • Time and money: There is an old adage that says: time is money. Performance tuning takes time to do it properly. Setting up test cases and even possibly learning the performance tuning tools takes time and effort.

+   • Too little too late: This is quite an apt description of what developers tend to do as an afterthought. There is also an adage that says Too little too late. It helps nothing when the developers leave performance tuning until it is too late. The whole process of performance testing becomes rushed and is not done and tested properly, which actually defeats the whole purpose of performance tuning.

+   • Knowledge: There may be times when inexperienced developers need to do performance tuning. This comes back to an earlier point (time and money). When a developer does not know which tools to use and