
```cpp
class fn_call {
public:
    virtual void operator()() = 0;
};
void schedule_at(fn_call& fc, time t) {
    ...
}
...
void foo(int a, double b, char c) {
    ...
}
```

```cpp
class call_foo : public fn_call {
    int arg1;
    double arg2;
    char arg3;
public:
    call_foo(int a, double b, char c) : // constructor
        arg1(a), arg2(b), arg3(c) {
        // member initialization is all that is required
    }
    void operator()() {
        foo(arg1, arg2, arg3);
    }
};
```

```cpp
...
call_foo cf(3, 3.14, 'x'); // declaration/constructor call
schedule_at(cf, now() + delay);
// at some point in the future, the discrete event system
// will call cf.operator()(), which will cause a call to
// foo(3, 3.14, 'x')
```

Figure 10.5 Subroutine pointers and virtual methods: Class call_foo encapsulates a subroutine pointer and values to be passed to the subroutine. It exports a parameter-less subroutine that can be used to trigger the encapsulated call.

- 36. What is an abstract method (also called a pure virtual method in C++ and a deferred feature in Eiffel)?
- 37. What is reverse assignment? Why does it require a run-time check?
- 38. What is a vtable? How is it used?
- 39. What is the fragile base class problem?
- 40. What is an abstract (deferred) class?
- 41. Explain the importance of virtual methods for object closures.

## 10.5 Mix-In Inheritance

When building an object-oriented system, it is often difficult to design a perfect inheritance tree, in which every class has exactly one parent. A cat may be an animal, a pet, a family_member, or an object_of_affection. A widget in the company database may be a sortable object (from the reporting system's perspective), a graphable object (from the window system's perspective), or a storable_object (from the file system's perspective); how do we choose just one?

In the general case, we could imagine allowing a class to have an arbitrary number of parents, each of which could provide it with both fields and methods (both abstract and concrete). This sort of “true” multiple inheritance is provided by several languages, including C++, Eiffel, CLOS, OCaml, and Python; we will consider it in Section 10.6. Unfortunately, it introduces considerable complexity in both language semantics and run-time implementation. In practice, a more limited mechanism, known as mix-in inheritance, is often all we really need.

### EXAMPLE 10.51 The motivation for interfaces

Consider our widgets, for example. Odds are, the reporting system doesn't really define what a widget is; it simply needs to be able to manipulate widgets in certain well-defined ways—to sort them, for example. Likewise, the windowing system probably doesn't need to provide any state or functionality for widgets; it simply needs to be able to display them on a screen. To capture these sorts of requirements, a language with mix-in inheritance allows the programmer to define the interface that a class must provide in order for its objects to be used in certain contexts. For widgets, the reporting system might define a sortable_object interface; the window system might define a graphable_object interface; the file system might define a storable_object interface. No actual functionality would be provided by any of the interfaces: the designer of the widget class would need to provide appropriate implementations.

In effect—as we noted in Section 10.4.2—an interface is a class containing only abstract methods—no fields or method bodies. So long as it inherits from only one “real” parent, a class can “mix in” an arbitrary number of interfaces. If a formal parameter of a subroutine is declared to have an interface type, then any class that implements (inherits from) that interface can be passed as the corresponding actual parameter. The classes of objects that can legitimately be passed need not have a common class ancestor.

In recent years, mix-ins have become a common approach—arguably the dominant approach—to multiple inheritance. Though details vary from one language to another, interfaces appear in Java, C#, Scala, Objective-C, Swift, Go, Ada 2005, and Ruby, among others.

### EXAMPLE 10.52 Mixing interfaces into a derived class

Elaborating on our widget example, suppose that we have been given general-purpose Java code that will sort objects according to some textual field, display a graphic representation of an object within a web browser window (hiding and refreshing as appropriate), and store references to objects by name in a dictionary data structure. Each of these capabilities would be represented by an interface.

If we have already developed some complicated class of widget objects, we can make use of the general-purpose code by mixing the appropriate interfaces into classes derived from widget, as shown in Figure 10.6.

### 10.5.1 Implementation

In a language like Ruby, Objective-C, or Swift, which uses dynamic method lookup, the methods of an interface can simply be added to the method dictionary of any class that implements the interface. In any context that requires the interface type, the usual lookup mechanism will find the proper methods. In a language with fully static typing, in which pointers to methods are expected to lie at known vtable offsets, new machinery is required. The challenge boils down to a need for multiple views of an object.

### EXAMPLE 10.53 Compile-time implementation of mix-in inheritance

In Figure 10.6, method dictionary.insert expects a storable_object view of its parameter—a way to find the parameter's get_stored_name method. The get_stored_name method, however, is implemented by augmented_widget, and will expect an augmented_widget view of its parameter—a way to find the object's fields and other methods. Given that augmented_widget implements three different interfaces, there is no way that a single vtable can suffice: its first entry can't be the first method of sortable_object, graphable_object, and storable_object simultaneously.

The most common solution, shown in Figure 10.7, is to include three extra vtable pointers in each augmented_widget object—one for each of the implemented interfaces. For each interface view we can then use a pointer to the place within the object where the corresponding vtable pointer appears. The offset of that pointer from the beginning of the object is known as the “this correction”; it is stored at the beginning of the vtable.

Suppose now that we wish to call dictionary.insert on an augmented_widget object w, whose address is currently in register r1. The compiler, which knows the offset c of w’s storable_object vtable pointer, will add c to r1 before passing it to insert. So far so good. What happens when insert calls storable_object.get_stored_name? Assuming that the storable_object view of w is available in, say, register r1, the compiler will generate code that looks something like this:

```
r2 = r1    --- vtable address
r3 = r2    --- this correction
3 * r1 = r1 --- address of w
call r(r2+4) --- method address
```

Here we have assumed that the this correction occupies the first four bytes of the vtable, and that the address of get_stored_name lies immediately after it, in the table’s first regular slot. We have also assumed that this should be passed in register r3, and that there are no other arguments. On a typical modern machine this code is two instructions (a load and a subtraction)

```
public class widget { ...
}
interface sortable_object {
String get_sort_name();
bool less_than(sortable_object o);
// All methods of an interface are automatically public.
}
interface graphable_object {
void display_at(Graphics g, int x, int y);
// Graphics is a standard library class that provides a context
// in which to render graphical objects.
}
interface storable_object {
String get_stored_name();
}
class named_widget extends widget implements sortable_object {
public String name;
public String get_name() { return name; }
public bool less_than(sortable_object o) {
return (name.compareTo(o.get_sort_name()) < 0);
} // compareTo is a method of the standard library class String.
}
class augmented_widget extends named_widget
implements graphable_object, storable_object {
... // more data members
public void display_at(Graphics g, int x, int y) {
... // series of calls to methods of g
}
public String get_stored_name() {return name;}
}
...
class sorted_list {
public void insert(sortable_object o) { ...
public storable_object first() { ...
}
class browser_window extends Frame {
// Frame is the standard library class for windows.
public void add_to_window(graphable_object o) { ...
...
}
class dictionary {
public void insert(storable_object o) { ...
public storable_object lookup(String name) { ...
...
}
}
```

Figure 10.6 Interface classes in Java. By implementing the sortable_object interface in named_widget and the graphable_object and storable_object interfaces in augmented_widget, we obtain the ability to pass objects of those classes to and from such routines as sorted_list.insert, browser_window.add_to_window, and dictionary.insert.
