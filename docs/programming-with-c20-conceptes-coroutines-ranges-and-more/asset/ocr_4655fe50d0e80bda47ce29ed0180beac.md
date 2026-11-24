```
for(int i = 0; i < 5; ++i) { UseCounterValue(counter()); }
// other code
for(int i = 0; i < 5; ++i) { UseCounterValue(counter()); }
}
```

That works, but this solution is far from being nice. We can use counter only for one algorithm, as it counts up monotonically, and we have no way to reset the internal value of counter. Even if we would add some kind of reset mechanism, counter will never be usable in a multi-threading context. Ideally, the algorithm’s generator could just be resumed where it was suspended, keeping its state. We could also spawn thousands of instances of the same generator, each of them starting at the same initial value, and keeping track of its own state. This suspend and resume with state preservation is exactly what coroutines give us.

# ## 2.2 What are Coroutines

We have just looked at regular functions and their limitations. Now it is time to see what coroutines can do for us, or in other words, what resumable functions are. Figure 2.1 on page 68 shows the difference in the control flow between a regular function and a coroutine control flow. As we can see there, a regular function is executed once in total. In contrast to that, a coroutine can suspend itself and return to the caller. This can happen multiple times and a coroutine is also able to call another coroutine.

# ### 2.2.1 Generating a sequence with coroutines

Instead of having a non-interruptible control flow where some kind of callback mechanism is required to signal a change to the caller, we can use coroutines to suspend and resume them. Here is such an implementation:

```
IntGenerator Returning a coroutine object
counter(int start, int end)
```