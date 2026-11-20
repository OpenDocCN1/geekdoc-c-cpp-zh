The actual implementation is a little more complex, but this gives us a good idea of what's going on. The issue is that GetResults is called regardless of whether it's an IAsyncOperation or an IAsyncAction that doesn't return a result. The reason for this is because GetResults is in charge of propagating any errors that may have happened during the async method's implementation and will rethrow an exception if necessary.

The concern remains as to how the caller will wait for the process to be completed. To demonstrate what's involved, we'll create a non-member get to function. We'll begin with the following basic outline, which is based on the preceding conceptual outline method:

```
template <typename D>
auto get(D const& async)
{
    if (async.Status() !=
        AsyncStatus::Completed)
    {
        // Wait for the completion
    }
    return async.GetResults();
}
```

We'll use the return statement unilaterally since our function template will work with all four async interfaces. The C++ language makes special provisions for genericity, which we can appreciate.

Each of the four async interfaces has a unique Completed member that may be used to register a delegate, which will be invoked when the async method completes. In most situations, C++/WinRT will construct the delegate for