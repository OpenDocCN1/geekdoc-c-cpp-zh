![](bbox=[0.1, 0.1, 0.9, 0.45])

The original **ival_box** class hierarchy appears unchanged surrounded by implementation classes.

# ### 21.2.3.1 Critique

The abstract class design is flexible and almost as simple to deal with as the equivalent design that relies on a common base defining the user-interface system. In the latter design, the windows class is the root of a tree. In the former, the original application class hierarchy appears unchanged as the root of classes that supply its implementations. From the application's point of view, these designs are equivalent in the strong sense that almost all code works unchanged and in the same way in the two cases. In either case, you can look at the **ival_box** family of classes without bothering with the window-related implementation details most of the time. For example, we would not need to rewrite `interact()` from §21.2.1 if we switched from one class hierarchy to the other.

In either case, the implementation of each **ival_box** class must be rewritten when the public interface of the user-interface system changes. However, in the abstract class design, almost all user code is protected against changes to the implementation hierarchy and requires no recompilation after such a change. This is especially important when the supplier of the implementation hierarchy issues a new "almost compatible" release. In addition, users of the abstract class hierarchy are in less danger of being locked into a proprietary implementation than are users of a classical hierarchy. Users of the **ival_box** abstract class application hierarchy cannot accidentally use facilities from the implementation because only facilities explicitly specified in the **ival_box** hierarchy are accessible; nothing is implicitly inherited from an implementation-specific base class.

The logical conclusion of this line of thought is a system represented to users as a hierarchy of abstract classes and implemented by a classical hierarchy. In other words:

+   - Use abstract classes to support interface inheritance (§3.2.3, §20.1).
+   - Use base classes with implementations of virtual functions to support implementation inheritance (§3.2.3, §20.1).