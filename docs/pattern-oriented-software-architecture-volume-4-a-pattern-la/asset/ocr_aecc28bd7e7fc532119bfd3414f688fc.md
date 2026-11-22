# Decorator

When realizing an adaptable and flexible Encapsulated Implementation (313) or Front Controller (339) ... ... at times we want to add responsibilities to an individual object, but not to the methods of its corresponding class.

♦♦♦♦

It is sometimes necessary to extend the methods of an object dynamically with additional pre- and post-processing behavior, such as data compression, logging, or security checks. Such extensions, however, should not affect other instances of the same class if they do not need these extensions.

Integrating the additional behavior into the class directly, and allowing it to be switched on or off depending on the needs of an object's clients, is at best a short-term solution to this problem. Over time the class becomes polluted with a 'shopping list' of optional behavior that only few clients need and use, but for which all clients (and developers) must pay in terms of resource consumption, performance overhead, and complexity. Separating the add-on behavior avoids such bloat, but introduces a challenge: clients generally do not wish to distinguish between accessing and using the 'core' object versus a new object augmented with additional behavior.

Therefore:

Wrap the original object in a decorator object whose interface conforms to the original object. Implement the optional, extra functionality within the decorator object, and forward requests on its interface to the original object after or before its add-on functionality is executed.

![](bbox=[0.15, 0.72, 0.9, 0.86])