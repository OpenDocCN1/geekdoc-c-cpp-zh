The UserGreeting class does not know where it gets an IContextInfo-aware service object from. If you decorate the ContextInfo property with the Import attribute, the composition container binds the right object to the property.

When you build and run the application, it will work as you expect — binding the application and its dynamic parts, as shown in Figure 10-22.

![](bbox=[0.146, 0.233, 0.803, 0.333])

FIGURE 10-22: Application with dynamic parts

This simple example has shown just a taste of how MEF helps in composing applications. To understand what's behind the scenes, it's time to dive a bit deeper into MEF concepts.

# Basic MEF Concepts

As you have just seen, programming with MEF is easy. However, architecting your applications so that they can easily leverage the potential that MEF provides requires an understanding of the primary concepts.

The fundamental concept of MEF is parts. An application is built of parts. During construction, you do the following:

+   Export the services parts offer to be utilized by other parts

+   Import the services your parts intend to use

+   Compose the parts so that they provide the functionality you want to achieve

# Parts and Contracts

Parts export services other parts may need, and optionally import services offered by other parts. MEF's default discovery mechanism to identify parts is based on standard .NET attributes defined in the System.ComponentModel.Composition namespace. Parts are decorated with the Export or Import attributes. To be recognized as a part, the corresponding entity should contain at least one export. Entities containing only imports are not taken into account as parts.

The loosely coupled nature of dynamic applications works with the idea that parts do not depend directly on one another. The thing that determines this dependency between parts is called a contract. Parts explicitly mark their intentions to be bound with other parts using contracts. Exported parts say, “Hey, I implement the contract named Foo. If there is anyone wanting to use Foo, here I am.” Parts having Import attributes say, “In order to work, I need a part supporting the contract named Foo. Is there anyone who could provide an implementation for me?”