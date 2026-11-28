+     
+      * * of protected internal is "access limited to this program or types derived from the containing class."
+      * Private, which is selected by including a *private* modifier in the member declaration. The intuitive meaning of *private* is "access limited to the containing type."

> > **JESSE LIBERTY** While there is always a default accessibility, it is good programming practice to declare the accessibility explicitly. This makes for code that is easier to read and far easier to maintain.

> > **JON SKEET** The default accessibility is nicely chosen in C#: It's always the most restrictive level available, with the exception of making a property getter/setter more restrictive than the overall property declaration. I used to prefer to leave the accessibility as an implicit value, but I've come around to Jesse's point of view over time. Making anything explicit indicates that you are aware that a choice exists, and that you have deliberately chosen this particular option. If you leave the choice implicit, it could be because you wanted that option—or it could be because you forgot there was a choice to make in the first place.

Depending on the context in which a member declaration takes place, only certain types of declared accessibility are permitted. Furthermore, when a member declaration does not include any access modifiers, the context in which the declaration takes place determines the default declared accessibility.

+     
+      * Namespaces implicitly have *public* declared accessibility. No access modifiers are allowed on namespace declarations.
+      * Types declared in compilation units or namespaces can have *public* or *internal* declared accessibility and default to *internal* declared accessibility.
+      * Class members can have any of the *five kinds of declared accessibility* and default to *private* declared accessibility. (Note that a type declared as a member of a class can have any of the *five kinds of declared accessibility*, whereas a type declared as a member of a namespace can have only *public* or *internal* declared accessibility.)

> > **VLADIMIR RESHETNIKOV** If a sealed class declares a *protected* or *protected internal* member, a warning is issued. If a static class declares a *protected* or *protected internal* member, a compile-time error occurs (CS1057).



![](bbox=[0.0, 0.52, 0.08, 0.72])