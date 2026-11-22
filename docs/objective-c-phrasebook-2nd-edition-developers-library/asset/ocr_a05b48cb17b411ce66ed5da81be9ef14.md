which they are called is undefined. Objective-C has an equivalent. The +load method on a class is called when the class is registered with the runtime, before the `main()` function.

It is not safe to send arbitrary messages from this method. The class itself, all of its superclasses, and the constant string class are all guaranteed to have been loaded. Other classes might have been, but this is not guaranteed, and even if it works for you, it might not work if the load order changes slightly.

A safer alternative is the `+initialize` method. This is called automatically, by the runtime, when the first message is sent to the class. Typically, the first message will be something like `+alloc`, to create an instance of the class, but it might be something requesting the class name or a singleton instance.

The `+initialize` method lets you perform lazy initialization of things the class needs. This won't be called before the `main()` function, so everything will be loaded already and the process will be in a well-defined state.

If you implement both of these methods, you can see the order of execution. First the `+load` method is called, as soon as the class is loaded. When the run-time loader finishes, it calls the `main()` function. When you send a message to the class, the `+initialize` method is called, then the method you actually called, and then you can send an `-init` message to the returned