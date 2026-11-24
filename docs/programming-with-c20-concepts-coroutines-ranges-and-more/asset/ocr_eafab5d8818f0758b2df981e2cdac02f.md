will see that; except for the co_part before yield and the special return type, the syntax looks straight like that in other languages.

Coroutines are functions that can suspend themselves and be resumed by a using function. Every time a coroutine reaches a co_yield, the coroutine suspends itself and yields a value. While suspended, the entire state is preserved and used again when resumed. This is the difference to the definition of a regular function as we know it.

# ## 2.3 The elements of Coroutines in C++

Before we are ready to write and understand coroutines in C++, we need to cover the elements a coroutine consists of and some terminology. While doing that we will look at implementation strategies for coroutines used in C++.

# ### 2.3.1 Stackless Coroutines in C++

Coroutines come in two flavors, stackful and stackless coroutines. C++20 brings us stackless coroutines. What that means is the following: A coroutine can be seen as a transformation of a coroutine-function into an finite state machine (FSM). The FSM maintains the internal state, where the coroutine was left when it returned earlier, the values that were passed to the coroutine upon creation. This internal state of the FSM, as well as the values, passed to the coroutine, need to be stored somewhere. This storage section is called a coroutine-frame.

The approach C++20 implements is to store the coroutine-frame in a stackless manner, meaning the frame is allocated on the heap. As we will later see, the heap-allocation is done by the compiler automatically every time a coroutine is created.

# ### 2.3.2 The new kids on the block: co_await, co_return and co_yield

We saw in our previous coroutine example that there is a new keyword co_yield. Aside from this, we have two others: co_return and co_await. Whenever we use one of these keywords in a function, this function automatically becomes a coroutine. In C++, these three keywords are the syntactic markers for a coroutine.

The difference between the three keywords is summarized in Table 2.1 on page 70.