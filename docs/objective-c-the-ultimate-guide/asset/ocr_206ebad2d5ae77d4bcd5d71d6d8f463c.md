# COMMAND

The Command design pattern encapsulates a request as an object, allowing you to parameterize clients, queue or log requests, and offer undoable activities. The request object connects one or more operations on a single receiver. The Command pattern distinguishes between objects that make a request and those that receive and execute that request. For example, Mechanism of targeted action.

# COMPOSITE

The Composite design pattern assembles linked elements into tree structures to describe part-whole hierarchies. It allows clients to handle individual objects and object combinations consistently. It is a component of the Model-View-Controller aggregation pattern. For example, View Hierarchy.

# ITERATOR

The Iterator design pattern enables sequential access to the components of a collection or other aggregate object without disclosing its underlying representation. The Iterator pattern moves the accessing and traversal of a collection’s items from the collection itself to an iterator object. Iterator provides an interface for accessing collection items and maintains the current element’s position. Different iterators may implement distinct traversal strategies. For example, Enumerators.

# MEDIATOR

The Mediator design pattern specifies an item that encapsulates how a collection of things communicate. The mediator encourages loose coupling by preventing objects from explicitly referencing one another, enabling us to modify their interaction independently. This increases the reusability of some items. In this paradigm, a “mediator object” centralizes complicated communication and control logic across system components. These objects inform the mediator object when their status changes and reply to requests made by the mediator object. Instances include Controller Classes in the AppKit Framework and View Controllers in UIKit.

# SINGLETON

The Singleton design pattern assures that a class has only one instance and gives a global point of access to that instance. The class maintains track of its one instance and prevents further instances from being generated.