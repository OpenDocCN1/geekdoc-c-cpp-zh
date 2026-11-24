
If there are multiple instances of Outer, each instance will have a different n, and calls to Inner.bar will access the appropriate n. To make this work, each instance of Inner (of which there may of course be an arbitrary number) must contain a hidden pointer to the instance of Outer to which it belongs. If a nested class in Java is declared to be static, it behaves as in C++ and C#, with access to only the static members of the surrounding class.

Java classes can also be nested inside methods. Such a local class has access not only to all members of the surrounding class but also to the parameters and variables of the method in which it is nested. The catch is that any parameters or variables that the nested class actually uses must be “effectively final”—either declared final explicitly or at least never modified (by the nested class, the surrounding method, or any other code) after the nested class is elaborated. This rule permits the implementation to make a copy of the referenced objects rather than maintaining a reference (i.e., a static link) to the frame of the surrounding method.

Inner and local classes in Java are widely used to create object closures, as described in Section 3.6.3. In Section 9.6.2 we used them as handlers for events. We also noted that a local class in Java can be anonymous: it can appear, in-line, inside a call to new (Example 9.54).

## 10.2.4 Type Extensions

Smalltalk, Objective-C, C, Eiffel, C++, Java, and C# were all designed from the outset as object-oriented languages, either starting from scratch or from an existing language without a strong encapsulation mechanism. They all support a module-as-type approach to abstraction, in which a single mechanism (the class) provides both encapsulation and inheritance. Several other languages, including Modula-3 and Oberon (both successors to Modula-2), CLOS, Ada 95/2005, and Fortran 2003, can be characterized as object-oriented extensions to languages in which modules already provide encapsulation. Rather than alter the existing module mechanism, these languages provide inheritance and dynamic method binding through a mechanism for extending records.

In Ada 2005, our list and queue abstractions could be defined as shown in Figure 10.2. To control access to the structure of types, we hide them inside Ada packages. The procedures initialize, finalize, enqueue, and dequeue of g_list.queue can convert their parameter self to a list_ptr, because queue is an extension of list. Package g_list.queue is said to be a child of package g_list because its name is prefixed with that of its parent. A child package in Ada is similar to a derived class in Eiffel or C++, except that it is still a manager, not a type. Like Eiffel, but unlike C++, Ada allows the body of a child package to see the private parts of the parent package.

### EXAMPLE 10.23 List and queue abstractions in Ada 2005

All of the list and queue subroutines in Figure 10.2 take an explicit first parameter. Ada 95 and CLOS do not use “object.method()” notation. Python and Ada 2005 do use this notation, but only as syntactic sugar: a call to A.B(C, D)

```
generic
type item is private; -- Ada supports both type
default_value : item; -- and value generic parameters
package g_list is
list_err : exception;
type list is tagged private;
-- 'tagged' means extendable; 'private' means opaque
type list_node_ptr is access all list_node;
-- 'all' means that this can point at 'aliased' nonheap data
procedure initialize(self : access list_node; v : item := default_value);
-- 'val' will get default value if second parameter is not provided
procedure finalize(self : access list_node);
function get_val(self : access list_node) return item;
function predecessor(self : access list_node) return list_node_ptr;
function successor(self : access list_node) return list_node_ptr;
function singleton(self : access list_node) return boolean;
procedure insert_before(self : access list_node; new_node : list_node_ptr);
procedure remove(self : access list_node);
type list is tagged private;
type list_ptr is access all list;
procedure initialize(self : access list);
procedure finalize(self : access list);
function empty(self : access list) return boolean;
function head(self : access list) return list_node_ptr;
procedure append(self : access list; new_node : list_node_ptr);
private
type list is tagged record
prev, next, head_node : list_node_ptr;
val : item;
end record;
type list is tagged record
head_node : aliased list_node;
-- 'aliased' means that an 'all' pointer can refer to this
end record;
end g_list;
...
package body g_list is
-- definitions of subroutines
...
end g_list;
```

Figure 10.2 Generic list and queue abstractions in Ada 2005. The tagged types list and queue provide inheritance; the packages provide encapsulation. Declaring self to have type access XX (instead of XX.ptr) causes the compiler to recognize the subroutine as a method of the tagged type: ptr.method(args) is syntactic sugar for method(ptr.args) If ptr refers to an object of a tagged type. Function delete_node (next page) uses the Unchecked_Deallocation library package to create a type-specific routine for memory reclamation. The expression list_ptr(self) is a (type-safe) cast. (continued)

```
with g_list;
generic package g_list.queue is
  -- import parent package
  -- dot means queue is child of g_list
  type queue is new list with private;
  -- 'new' means it's a subtype; 'with' means it's an extension
  type queue_ptr is access all queue;
  procedure initialize(self : access queue);
  procedure finalize(self : access queue);
  function empty(self : access queue) return boolean;
  function enqueue(self : access queue; v : item);
  function dequeue(self : access queue) return item;
  function head(self : access queue) return item;
private
  type queue is new list with null record;  -- no new fields
end g_list.queue;
...
with Ada.Unchecked_Deallocation;  -- for delete_node, below
package body g_list.queue is
  procedure initialize(self : access queue) is
  begin
    list_ptr(self).initialize;  -- call base class constructor
  end initialize;
  procedure finalize(self : access queue) is ...  -- similar
  function empty(self : access queue) return boolean is ...  -- to initialize
  procedure enqueue(self : access queue; v : item) is
    new_node : list_node_ptr;  -- local variable
  begin
    new_node := new list_node;
    new_node.initialize;  -- no automatic constructor calls
    list_ptr(self).append(new_node);
  end enqueue;
  procedure delete_node is new Ada.Unchecked_Deallocation
    (Object => list_node, Name => list_node_ptr);
  function dequeue(self : access queue) return item is
    head_node : list_node_ptr;
    rtn : item;
  begin
    if list_ptr(self).empty then raise list_err; end if;
    head_node := list_ptr(self).head;
    head_node.remove;
    rtn := head_node.val;
    delete_node(head_node);
    return rtn;
  end dequeue;
  function head(self : access queue) return item is ...  -- similar to delete
end g_list.queue;
```

Figure 10.2 (continued)

is interpreted as a call to B(A, C, D), where B is declared as a three-parameter subroutine. Arbitrary Ada code can pass an object of type queue to any routine that expects a list; as in Java, there is no way for a derived type to hide the public members of a base type.

## 10.2.5 Extending without Inheritance

The desire to extend the functionality of an existing abstraction is one of the principal motivations for object-oriented programming. Inheritance is the standard mechanism that makes such extension possible. There are times, however, when inheritance is not an option, particularly when dealing with preexisting code. The class one wants to extend may not permit inheritance, for instance: in Java, it may be labeled final; in C#, it may be sealed. Even if inheritance is possible in principle, there may be a large body of existing code that uses the original class name, and it may not be feasible to go back and change all the variable and parameter declarations to use a new derived type.

For situations like these, C# provides extension methods, which give the appearance of extending an existing class:

### EXAMPLE 10.24 Extension methods in C#

```
static class AddToString {
  public static int toInt(this string s) {
    return int.Parse(s);
  }
}
```

An extension method must be static, and must be declared in a static class. Its first parameter must be prefixed with the keyword this. The method can then be invoked as if it were a member of the class of which this is an instance:

```
int n = myString.toInt();
```

Together, the method declaration and use are syntactic sugar for

```
static class AddToString {
  public static int toInt(string s) { // no 'this'
    return int.Parse(s);
  }
}
...
int n = AddToString.toInt(myString);
```

No special functionality is available to extension methods. In particular, they cannot access private members of the class that they extend, nor do they support dynamic method binding (Section 10.4). By contrast, several scripting languages, including JavaScript and Ruby, readily allow the programmer to add new methods to existing classes—or even to individual objects. We will explore these options further in Section 14.4.4.
