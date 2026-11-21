# Methods inherited from the System::Object class

Every class implicitly inherits the System::Object class. In other words, the System::Object class is the base class for every class, including user-defined classes. This means that all classes inherit the methods that are defined for the System::Object class. These methods are summarized in figure 14-3. I’ll describe the GetType method later in this chapter, and I’ll describe each of the other methods now.

Although the methods of the System::Object class are available to every class, a derived class can provide its own implementation of one or more of these methods. As a result, these methods may work differently from class to class.

For example, the default implementation of the ToString method returns the fully qualified name of the object’s type. Because that’s not very useful, it’s common to override the ToString method to provide a more useful string representation. For example, a Customer class might override the ToString method so it returns the customer’s name.

The Equals and GetHashCode methods are often used to provide a way to compare objects using values rather than instance references. Notice also that the Object class has a static ReferenceEquals method that provides the same function as the static Equals method. The ReferenceEquals method lets you test two objects for reference equality even if the class overrides the Equals method.

C++ uses a mechanism known as garbage collection to automatically manage memory. When the garbage collector determines that the system is running low on memory and that the system is idle, it frees the memory for any objects that don’t have any more references to them. Before it does that, though, it calls the Finalize method for each of those objects, even though the default implementation of this method doesn’t do anything. Although you can override the Finalize method to provide specific finalization code for an object, you rarely need to do that.

The last method shown in this figure is MemberwiseClone. You can use this method to create a simple copy of an object that doesn’t expose other objects as properties or fields. You’ll learn more about cloning objects in the next chapter.