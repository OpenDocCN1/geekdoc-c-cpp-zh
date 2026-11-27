
method. In using this top-down approach, we focus on the work flow that happens at the method level rather than focus on the implementation of its particular dependencies. At some point, though lower-level classes should be linked to the mainstream code. DIP suggest that this should happen via injection.

From the point of view of MS Visual Studio all classes and interfaces are contained in assemblies. When correctly organized, your assemblies will contain classes and interfaces that only pertain to a single group of related functionality [6].

Groups of two or more interrelated assemblies form components of the software system that is being developed. These components interact in a similarly well-defined and structured fashion. Components are not physical artifacts of deployment, like assembly dynamic-link libraries (DLLs), but are logical groupings of assemblies that share a similar theme.

In dependency management, components are no different from other programming constructs at lower levels. As with methods, classes, and assemblies, you can consider layers to be nodes in the dependency graphs. The same rules apply: keeping the dependency graph acyclic and ensuring a single responsibility.

There are several common layering patterns from which to choose for any project. The differentiating factor between the layering patterns is simply the number of layers used. The number of layers required correlates to the complexity of the solution; the complexity of the solution correlates to the complexity of the problem.

The difference between layers and tiers is the difference between the logical organization and physical deployment of code. Logically, you could separate an application in two or more layers, but physically deploy it into one tier.

With every tier you deploy to, you accept that you are crossing a network boundary, and with that comes a temporal cost: it is expensive to cross a processing boundary within the same machine, but it is much more expensive to cross a network boundary. However, deploying in tiers has a distinct advantage because it allows you to scale your application. If you deploy a web application that consists of a user interface layer, a logic layer, and a data access layer onto a single machine – thus a single tier – that machine now has a lot of work to do, and the number of users you can support will necessarily be lower. Were you to split the application’s deployment into two tiers – putting the database on one tier and the user interface and logic layers on another – you could actually scale the user interface layer both horizontally and vertically.

To scale vertically, you just increase the power of the computer by adding memory or processing units. This allows the single machine to achieve more by itself. However, you can also scale horizontally by adding completely new machines that perform exactly the same task. There would be multiple machines to host the web user interface code and a load balancer that would direct clients to the least busy machine at any point in time. Of course, this is not a panacea to supporting more concurrent users on a web application. This requires more care with data caching and user authentication, because each request made by a user could be handled by a different machine.

## 3 Navigation Visibility and Dependency Relationships

Navigation visibility refers to the ability of one object to interact with another object. When building navigation visibility we should transform the problem domain model into the corresponding design class diagram. Here are a few general guidelines:

- One-to-many associations that indicate a superior/subordinate relationship are usually navigated from superior to the subordinate.
- Mandatory associations, where objects in one class can’t exist without objects of another class, are usually navigated from the independent class to the dependent class.
- When an object needs information from another object, a navigation arrow might be required, pointing either to the object itself or to its parent in a hierarchy.
- Navigation visibility arrows may be bidirectional, for example when an object might need to send a message to another object as well as the reverse.

To resolve the problem of bidirectional navigation visibility arrows one can apply the observer/listener design pattern. It is a design pattern in which an object, called the publisher, maintains a list of its dependents, called subscribers (observers, listeners), and notifies them automatically of any state changes, usually by calling one of their methods. It is mainly used to implement distributed event handling systems. This pattern is also a key part in the familiar MVC architectural pattern. The observer/listener pattern is implemented in numerous programming libraries and systems, including almost all GUI toolkits.

The observer/listener pattern can cause memory leaks, known as the lapsed listener problem, because in basic implementation it requires both explicit registration and explicit deregistration, as in the dispose pattern, because the publisher holds strong references to the observers/listeners, keeping them alive.

Herewith we provide an implementation of the observer/listener pattern based on C# mechanism of events and delegates. This implementation is free from the lapsed listener problem.

Let's create class Account as it's shown in Figure 1, with the related class AccountEventArgs like in Figure 2. The Subscriber class interface can look like in Figure 3. The related Subscriber classes should implement this interface as it's shown in Figure 4. The Publisher class may look like in Figure 5.

This implementation is used to create an agreement/contract between the Publisher and Subscriber classes by determining the signature of the corresponding event handler method. The code in Figure 6 shows the Main class where a publisher object and a number of subscriber objects are instantiated.

From now on all subscribers will be informed about the changes made by the Publisher to the object of class Account (they will listen for the related event, Published, to fire); bidirectional visibility arrows will disappear.

```csharp
public class Account {
public string AccountNumber { get; set; }
public override string ToString() {
return string.Format("Account {0}", AccountNumber);
}
}
```

### Figure 1: Class Account

```csharp
public class AccountEventArgs : EventArgs {
public Account MyAccount { get; set; }
}
```

### Figure 2: Class AccountEventArgs

```csharp
public interface ISubscriber {
void OnPublished(object source, AccountEventArgs args);
}
```

### Figure 3: Interface ISubscriber

```csharp
public class Subscriber1 : ISubscriber {
public void OnPublished(object source, AccountEventArgs args) {
Console.WriteLine("Subscriber1 getting info about {0}", args.MyAccount);
}
}

public class Subscriber2 : ISubscriber {
public void OnPublished(object source, AccountEventArgs args) {
Console.WriteLine("Subscriber2 getting info about {0}", args.MyAccount)
}
}
```

### Figure 4: Classes Subscriber1 and Subscriber2

```csharp
public class Publisher {
public void Publish(Account account) {
Console.WriteLine("Working with: {0}", account);
// To do: some stuff
OnPublished(account);
}
public event EventHandler<AccountEventArgs> Published;
protected virtual void OnPublished(Account account) {
    if (Published != null) // any subscribers?
        Published(this, new AccountEventArgs() { MyAccount = account });
}
}
```

### Figure 5: Class Publisher

```csharp
class Program {
    static void Main(string[] args) {
        Account account = new Account() { AccountNumber = "12345" };
        Publisher publisher = new Publisher();
        ISubscriber sub1 = new Subscriber1();
        publisher.Published += sub1.OnPublished;
        ISubscriber sub2 = new Subscriber2();
        publisher.Published += sub2.OnPublished;
        publisher.Publish(account);
    }
}
```

### Figure 6: Class Main

The observer/listener pattern is also used to implement the two-way data binding operations in Universal Windows Platform applications to resolve cyclical dependencies between view and domain layers. The data binding does not know when the data to which it is bound has been changed. The domain layer object needs to inform the data binding of any modifications by sending a PropertyChanged event to the view layer. This event is part of the interface named INotifyPropertyChanged, and all object that support two-way data binding should implement this interface (it is defined in the System.ComponentModel namespace) as in Figure 7. The OnPropertyChanged method raises the PropertyChanged event. The PropertyChangedEventArgs parameter to the PropertyChanged event should specify the name of the property that has changed. This value is passed in as a parameter to the OnPropertyChanged method as it's shown in Figure 8 for the property EmailAddress.

```csharp
public class Customer : INotifyPropertyChanged {
...
public event PropertyChangedEventHandler PropertyChanged;
protected virtual void OnPropertyChanged(string propertyName) {
    if (PropertyChanged != null) {
        PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
    }
}
}
```

### Figure 7: Domain layer class Customer
