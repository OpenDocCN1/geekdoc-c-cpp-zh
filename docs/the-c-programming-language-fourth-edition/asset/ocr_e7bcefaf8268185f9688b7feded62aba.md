[5] Use dynamic_cast to a pointer type when failure to find the required class is considered a valid alternative; §22.2.1.1.

[6]
Use double dispatch or the visitor pattern to express operations on two dynamic types (unless you need an optimized lookup); §22.3.1.

[7]
Don't call virtual functions during construction or destruction; §22.4.

[8]
Use typedef to implement extended type information; §22.5.1.

[9]
Use typedef to find the type of an object (and not to find an interface to an object); §22.5.

[10] Prefer virtual functions to repeated switch-statements based on typedef or dynamic_cast; §22.6.

This page intentionally left blank

# Templates

> > Your quote here.
> > - B. Stroustrup

+   - .
+   - Introduction and Overview
+   - .