Should an exception occur in the first stage, we end up directly in ①. As with every other exception, all objects already allocated in the try-block are destroyed. Our coroutine is unusable at this point. We are at this stage roughly as long as the evaluation of initial_suspend is not finished. After that, we are in stage 2.

# Option 1: Let it crash

Now, the customization point unhandled_exception comes into play. Each exception that occurs in our coroutine's body or in the other customization points of the PromiseType will cause a call to unhandled_exception. Here, we can decide what to do. The codeless approach is to leave unhandled_exception empty. If unhandled_exception returns to our coroutine FSM, the compiler shuts down the coroutine by calling final_suspend. This call to final_suspend is outside the compiler-generated try-catch block, which is the reason why final_suspend must be marked as noexcept. To recap, leaving unhandled_exception masks the exception, and your program will likely crash shortly after.

# Option 2: Controlled termination

This leads us to a second possible implementation of unhandled_exception, call either std::terminate or abort in the body. This terminates the program effectively and gives you a chance to set a break-point with a debugger to see the call stack.

# Option 3: Re-throw the exception

A third approach is the re-throw the exception in the body of unhandled_exception . That way, the exception reaches the outer try-catch block, which we added in our former example. This allows us to deal with the exception outside of the coroutine. As before, the coroutine is still unusable, and all objects get destroyed, but we have a chance for a re-run with different input values or so.

Of course, we can also do more things in unhandled_exception, regardless of which of the options we implement. We can always write a dedicated log message or similar things, and do whatever suits our environment best afterward. This is the freedom we have, thanks to the customization points.