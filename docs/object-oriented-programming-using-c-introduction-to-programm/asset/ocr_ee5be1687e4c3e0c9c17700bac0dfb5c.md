Remember: For most C++ classes, data is `private` or `protected`, and most functions are `public`. Most inheritance is activated with `public` access so that child class members retain the same access that's available in the parent class. However, you can achieve a variety of effects by inheriting with any of the three access specifiers, and overriding the access specifier for particular child class members.

> > As a real-life analogy of a situation in which child class members should have varying privileges, consider a parent with money that is accessible to a child for some functions such as `payCollegeTuition()` but not for others, such as `throwWildParty()`.

# # T T F
## »TWO TRUTHS AND A LIE: OVERRIDING INHERITED ACCESS

+   1. Base class members that are `private`, `protected`, or `public` can be inherited with `private`, `protected`, or `public` access; therefore there are nine possible combinations.
+   2. You can override the class access specifier for any specific class members; when you do so for functions, you do not use parentheses after the function name.
+   3. With `protected` inheritance specifier, all members of the base class become protected in the child class.

# # OVERRIDING AND OVERLOADING PARENT CLASS FUNCTIONS

When a new class is derived from an existing class, the derived class has access to nonprivate member functions in the base class. The new class also can have its own member functions. Those functions can have names that are identical to the function names in the base class. Any child class function with the same name and argument list as the parent overrides the parent function; any child class function with the same name as the parent, yet with an argument list that differs from the parent's, overloads the parent function.

> > When a child class function overrides a parent class function, the parent class function can still be called if you have redefined the function.

Recall the `Person` class from Figure 10-8, and repeated for your convenience in Figure 10-42. (In this example, the data fields have been declared `protected` so a child class can access them directly.) It contains three fields (`idNum`, `LastName`, and `firstName`) and three functions (`setFields()`, `outputData()`, and `getId()`).