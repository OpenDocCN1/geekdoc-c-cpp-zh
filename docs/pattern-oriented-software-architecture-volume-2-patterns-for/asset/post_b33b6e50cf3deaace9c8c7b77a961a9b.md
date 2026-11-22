
## 6.4 Select a concurrency strategy.

In concurrent or networked systems, multiple clients can access a particular extension interface simultaneously. Implementations of different extension interfaces may share state and resources within the component. Critical sections and state within the component's implementation must be serialized therefore to prevent corruption from concurrent access by clients.

The Active Object (369) and Monitor Object (399) concurrency patterns, as well as the Scoped Locking (325), Strategized Locking (333), and Thread-Safe Interface (345) synchronization patterns, define various tactics and mechanisms for protecting critical sections and state within components.

## 6.5 Implement the extension interface functionality using the selected component implementation strategy.

This implementation activity is largely domain- or application-specific, so there are no general issues to address.

- In our TMN framework example we implement components using multiple interface inheritance. Our components do not require explicit reference counting, because Java provides automatic garbage collection.

For simplicity, we do not illustrate the component concurrency strategy. To identify different extension interfaces uniquely, we define an InterfaceID class that enumerates all interface identifiers. These are defined to be integers via the following types:

```
// Definition of InterfaceID:
public class InterfaceID {
  public final static int ID_ROOT = 0;
  public final static int ID_MANOBJ = 1;
  public final static int ID_DUMP = 2;
  public final static int ID_RENDER = 3;
  public final static int ID_PORT = 4;
  public final static int ID_COMM = 5;
}
```

A more sophisticated implementation could use a repository of interface identifiers. In this case, unique identifiers could be generated automatically by tools to prevent name clashes when different component providers define different interfaces. We could also use a String as the identifier type rather than an int. This might improve the readability and debuggability of the component system, but at the expense of larger memory footprint and slower lookup time.

One of the component types in the management application console represents a connection between two ports. This component supports the extension interfaces IManagedObject, IRenderer, IConnection, and IDump. We implement all extension interfaces using Java interface inheritance:

```
// Definition of ConnectionComponent:
public class ConnectionComponent implements
IManagedObject, IRenderer, IDump, IConnection {
    // <table> contains all properties.
    private Hashtable table = new Hashtable();

    // <listener> contains event sinks.
    private Hashtable listeners = new Hashtable();
    private long nListeners = 0;

    private IPort port1, port2;
    private String filterExpression;

    // <<Root>> method.
    public IRoot getExtension( int ID)
        throws UnknownEx {
        switch(ID) {
            case InterfaceID.ID_ROOT:
            case InterfaceID.ID_MANAGEDOBJ:
            case InterfaceID.ID_DUMP:
            case InterfaceID.ID_RENDER:
            case InterfaceID.ID_CONNECTION:
                return this;
            default:
                throw new UnknownEx( ID);
        }
    }
}
```

Note how the getExtension() interface uses a switch statement to determine which interface is supported by the component. Had the identifier type been defined as a String rather than an int, we would have used a different type of lookup strategy such as linear search, dynamic hashing, or perfect hashing [Sch98a].

```
// Definition of IManagedObject:
public void setValue( String key, Object value) {
    table.put( key, value);
}

public Object getValue (String key)
throws WrongKeyEx {
    WrongKeyEx wKEx = new WrongKeyEx ();
    if (!table.containsKey (key)) {
        wKEx.addKey (key); throw wKEx;
    }
    return table.get (key);
}
// Additional methods from <IManagedObject>.
public void setMultipleValues
(Vector keys, Vector values) { /* ... */ }
public Vector getMultipleValues
(Vector keys) throws WrongKeyEx { /* ... */ }
public long addNotificationListener
(INotificationSink sink) { /* ... */ }
public void removeNotificationListener
(long handle) { /* ... */ }
public void setFilter (String expr) { /* ... */ }
// <IDump> and <IRender> methods.
public String dump () { /* ... */ }
public void render () { /* ... */ }
// <IConnection> methods.
public void setPort1 (IPort p1) { port1 = p1; }
public void setPort2 (IPort p2) { port2 = p2; }
public IPort getPort1 () { return port1; }
public IPort getPort2 () { return port2; }
public void openConnection () throws CommErrorEx { }
public void closeConnection () throws CommErrorEx { }
```

## 7 Implement component factories.

Every component type must implement a factory that clients can use to obtain instances of the component type. This involves three sub-activities:

### 7.1 Define the association between component factories and components.

For every component type, a singleton [GoF95] component factory can be defined to create instances of this component type. Two strategies can be applied to implement this association:

- One component factory interface per component type. In this strategy a separate factory interface is defined for every component type and used to instantiate the component type. One component type could offer a component factory interface with a single method create(). Another component type could offer a selection of different methods for creating components. The Factory Method pattern [GoF95] can be used to implement this strategy. It requires clients to handle many different component factory interfaces, however.

- One component factory interface for all component types. In this strategy there is only one component factory interface that all concrete component factories must implement. This design enables clients to create different components in a uniform manner. For example, when a client creates a new component, it only must know how to invoke the generic component factory interface. The Abstract Factory design pattern [GoF95] can be used to implement this strategy.

### 7.2 Decide which functionality the factory will export.

Regardless of the strategy selected in implementation activity 7.1 (160), the following issues must be addressed when specifying the interface of a particular component factory:

- There could be one or more different methods for creating new components. These creation methods are similar to constructors in object-oriented programming languages, such as C++ or Java, in that they instantiate and initialize component types. Different types of initialization information might be necessary to construct a new component instance. For each of these alternatives, a separate create method is introduced with its own, possibly empty, set of initialization parameters.

- Methods could be available for finding existing components rather than creating them for each invocation. If component instances are already available and if they can be identified uniquely, a factory can be implemented using the Manager pattern [Som97]. In this case, its find() methods are passed a set of conditions as arguments, such as the primary key associated with each component. It then retrieves one or more components that adhere to the condition arguments.

- Clients can specify component usage policies. For example, one policy could provide a singleton implementation for a particular component type. Another policy could determine whether a specific component is expected to maintain its state persistently.

- Life-cycle management support for components is another candidate for the component factory interface. For example, methods to release existing components might be included in the component factory.

- For every managed object in our TMN framework, we provide a separate component factory, implemented as a singleton. The interface IFactory is generic and is supported by all concrete component factory implementations. It contains the create() method that clients use to instantiate a new component and to return the IRoot Interface to the caller:

```
// Definition of Factory:
public interface Factory {
    IRoot create ();
}
```

Every concrete component factory must implement this factory interface:

```
// Definition of ConnectionFactory:
public class ConnectionFactory implements Factory {
    // Implement the Singleton pattern.
    private static ConnectionFactory theInstance;

    private ConnectionFactory () { }

    public static ConnectionFactory getInstance () {
        if (theInstance == null)
            theInstance = new ConnectionFactory ();
        return theInstance;
    }

    // Component creation method.
    public IRoot create () {
        return new ConnectionComponent ();
    }
}
```

### 7.3 Introduce a component factory finder.

As the number of component types increases, the problem of how to find the associated component factories arises. One way to resolve this is to define a global component factory finder. This finder could maintain the associations between component types and their component factories, as specified in implementation activity 7.1 (160).

To obtain the component factory for a particular component type, clients must indicate to the component factory finder which component type they require. Component types must therefore be identified uniquely. A common way to implement this identification
