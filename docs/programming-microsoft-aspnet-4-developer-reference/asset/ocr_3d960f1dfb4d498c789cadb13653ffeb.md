Here's how you set a lifetime manager in code:

```
container
    .RegisterType<ILogger, DefaultLogger>(
        "Tracing",
        new ContainerControlledLifetimeManager());
```

Here's what you need, instead, to set a lifetime manager declaratively:

```
<register type="ILogger" mapTo="DefaultLogger"
    <lifetime type="singleton" />
</register>
```

Note, however, that the word singleton you assign to the type attribute is not a keyword or a phrase with special meaning. More simply, it is intended to be an alias for a type that must be declared explicitly:

```
<!-- Lifetime manager aliases -->
<alias alias="singleton"
    type="Microsoft.Practices.Unity.ContainerControlledLifetimeManager,
    Microsoft.Practices.Unity" />
<alias alias="perThread"
    type="Microsoft.Practices.Unity.PerThreadLifetimeManager,
    Microsoft.Practices.Unity" />
<alias alias="external"
    type="Microsoft.Practices.Unity.ExternallyControlledLifetimeManager,
    Microsoft.Practices.Unity" />
...
<!-- User-defined aliases -->
<alias alias="MyInterface"
    type="MyApplication.MyTypes.MyInterface, MyApplication.MyTypes" />
...
```

After you have the aliases all set, you can use alias names in the section where you register types.

# # Summary

Just as an architect designing a house wouldn't ignore building codes that apply to the concept, a software architect working in an object-oriented context shouldn't ignore principles of software design such as the SOLID principles discussed in this chapter when designing a piece of software. Proper application of these principles leads straight to writing software that is far easier to maintain and fix. It keeps the code readable and understandable and makes it easier to test, both during development and for refactoring and extensibility purposes.