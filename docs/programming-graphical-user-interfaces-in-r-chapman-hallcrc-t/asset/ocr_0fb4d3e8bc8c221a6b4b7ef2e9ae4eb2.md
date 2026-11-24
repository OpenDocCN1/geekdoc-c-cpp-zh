ject class encapsulates behaviors that all instances of the class share. Every class has at most one parent through which it inherits the behaviors of its ancestors. A subclass can override some specific inherited behaviors. The interface defined by a class consists of constructors, methods, properties, and signals.

The type system supports reflection, so we can, for example, obtain a list of the ancestors for a given class:

```
gTypeGetAncestors("GtkWidget")
```

```
[1] "GtkWidget" "GtkObject"
[3] "GInitiallyUnowned" "GObject"
```

For those familiar with object-oriented programming in R, the returned character vector could be interpreted as if it were a class attribute on an S3 object.

Single inheritance can be restrictive when a class performs multiple roles in a program. To circumvent this, GTK+ adopts the popular concept of the interface, which is essentially a contract that specifies which methods, properties and signals a class must implement. As with languages like Java and C#, a class can implement multiple interfaces, and an interface can be composed of other interfaces. An interface allows the programmer to treat all instances of implementing classes in a similar way. However, unlike class inheritance, the implementation of the methods, properties, and signals is not shared. For example, we list the interfaces implemented by GtkWidget:

```
gTypeGetInterfaces("GtkWidget")
```

```
[1] "AtkImplementorIface" "GtkBuildable"
```

We explain the constructors, methods, properties, and signals of classes and interfaces in the following sections and demonstrate them in the construction of a simple “Hello World” GUI, shown in Figure 6.1. A more detailed and technical explanation of GObject is available in Chapter 11.

# 6.3 Constructors

The next few sections will contribute to a unifying example that displays a button in a window. When clicked, the button will print a message to the R console. The first step in our example is to create a top-level window to contain our GUI. Creating an instance of a GTK widget requires calling a single R function, known as a constructor. Following R conventions, the constructor for a class has the same name as the class, except the first character is lowercase. The following statement constructs an instance of the GtkWindow class: