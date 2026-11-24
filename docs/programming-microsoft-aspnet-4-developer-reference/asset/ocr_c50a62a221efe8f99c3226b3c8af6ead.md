```
// Load information into the specified instance of the container
// if (containerElement == null)
containerElement.Configure(container);
}
```

As it turns out, Unity allows you to have multiple containers with different settings to load as appropriate. You can skip over all the preceding details by calling an extension method added in Unity 2.0:

```
var container = new UnityContainer();
container.LoadConfiguration();
```

It requires that you add a reference to the Microsoft.Practices.Unity.Configuration assembly.

# Lifetime Managers

Just like any other IoC framework, Unity allows you to assign a fixed lifetime to any managed instance of mapped types. By default, Unity doesn't apply any special policy to control the lifetime of the object returned for a registered type. It simply creates a new instance of the type each time you call the Resolve or ResolveAll method. However, the reference to the object is not stored, so a new one is required to serve a successive call.

The default behavior can be modified by using any of the predefined lifetime managers you find in Unity. Table 13-2 lists them.

| Class | Description |
|---|---|
| ContainerControlledLifetimeManager | Implements a singleton behavior for objects. The object is disposed of when you dispose of the container. |
| ExternallyControlledLifetimeManager | Implements a singleton behavior, but the container doesn't hold a reference to the object that will be disposed of when out of scope. |
| HierarchicalLifetimeManager | New in Unity 2.0, implements a singleton behavior for objects. However, child containers don't share instances with parents. |
| PerResolveLifetimeManager | New in Unity 2.0, implements a behavior similar to the transient lifetime manager except that instances are reused across build-ups of the object graph. |
| PerThreadLifetimeManager | Implements a singleton behavior for objects, but it's limited to the current thread. |
| TransientLifetimeManager | Returns a new instance of the requested type for each call. This is the default behavior. |

You can also create custom managers by inheriting the LifetimeManager base class.