```
context.SaveChanges();
}
}
// --- Other methods omitted from this listing
}
```

The BookRepository class implements the operations defined in the IBookRepository interface.

# Dependency Injection

Dependency Injection (DI) is an architectural pattern that helps keep components decoupled within the system, and provides a unified access to it. The DI pattern is not new. Implementations have been around for a long time in the Java platform, and some of them have been ported and new ones have been written for the .NET Framework (for example, Ninject, Spring.Net, Castle/Windsor, Unity, and Structured Map). Throughout this chapter, you will use Microsoft's Unity component.

> Dependency Injection is sometimes called Inversion of Control (IoC). There are community discussions about which naming is better, because IoC is a more generic pattern than DI. Throughout this chapter, DI is used, because it reflects the intention of the pattern better than IoC.

As its name says, DI is changing the way that different classes and interfaces are controlled, as well as how they are instantiated and accessed. The instantiation is not done by the function that is currently executing. Instead, instantiation is carried out by an external component (from the perspective of the executing code) — the container.

When you ask for a concrete instance from a DI container, you get an instance where dependencies (for example, references to a parent instance, or other linked instances) are resolved by the container.

There are different injection techniques that can be used by a DI container to inject dependencies of an entity:

+   - Constructor Injection — The entity gets the dependent objects in its constructor parameter or parameters (assuming it has more than one dependent object). Some or all parameters of a constructor are injected by the DI container when the given class is instantiated (and so its constructor is executed).
+   - Property (Setter) Injection — The entity gets its dependent object (or objects) through a property (or through several properties).
+   - Method Call Injection — The dependent objects of an entity are set by one or more methods call where the dependencies are passed in method parameters. This kind of injection is frequently used in the initialization of parent-child class hierarchies.