```
class ProfilerItem {
public:
    static const int QUEUED = 0;
    static const int SUBMIT = 1;
    static const int START = 2;
    static const int END = 3;
    cl_ulong times [4];

    ProfilerItem(cl_event event);
    cl_ulong getInterval (int first, int second);
};
```

Listing 3.43: The object that stores the time intervals.

called by the OpenCL implementation when the given event changes its status to CL_COMPLETE.

The object std::deque<ProfilerItem> profilerItems stores the list of event times. Every ProfilerItem object stores information about event times; the class that defines this object can be seen in listing 3.43. This list collects many time measures. The variable lock is needed because callback function can be called in parallel. The method handleEvent sets the callback function to be called after given the event finishes. This class also allows for setting the name of the object. This can be set to the name of the analyzed kernel.

The callback function is set by the method handleEvent shown in listing 3.44. The OpenCL C++ wrapper provides the method cl::Event::setCallback for registering callback function. The callback function will be called when cl::Event reaches the CL_COMPLETE state. The method cl::Event::setCallback can also register event callback functions for the CL_SUBMITTED, CL_RUNNING or CL_COMPLETE states. The user data passed to the callback function is the pointer to the current Profiler object.

```
cl::Event::setCallback

cl_int cl::Event::setCallback ( cl_int type, void (CL_CALLBACK *pfn_notify)
(cl_event event, cl_int command_exec_status, void *user_data),
void *user_data = NULL );

This method registers a user callback function for a specific command execution status. The registered callback function will be called when the execution status of command associated with event changes to the execution status specified by command_exec_status.
```

The method callbackFunction is implemented as shown in listing 3.45. This function creates ProfilerItem, which holds the times of the event stages. The lock mechanism on this method is as portable as possible: It just waits in an infinite loop until the variable lock is 0 and then it sets it to 1; perform operation and then set it back to 0. It could be done using some system specific implementation of a critical section, but it would just blur the code. Remember that when using event callbacks, it is important to ensure that the callback function is thread-safe.