A third use-case for DI is for configuration or environment-specific variables. For instance, we might define a “constant” API_URL, but then inject a different value in production vs. development.

Let's learn how to create our own services and the different ways of injecting them.

# # Dependency Injection Parts

To register a dependency we have to **bind it** to something that will **identify that dependency**. This identification is called the dependency **token**. For instance, if we want to register the URL of an API, we can use the string `API_URL` as the token. Similarly, if we’re registering a class, we can use the class itself as its **token** as we’ll see below.

Dependency injection in Angular has three pieces:

+   - the **Provider** (also often referred to as a binding) maps a _token_ (that can be a string or a class) to a list of dependencies. It tells Angular how to create an object, given a token.
+   - the **Injector** that holds a set of bindings and is responsible for resolving dependencies and injecting them when creating objects
+   - the **Dependency** that is what’s being injected

We can think of the role of each piece as illustrated below:

![](bbox=[0.125, 0.662, 0.875, 0.892])