If a subclass has an `extends` clause that specifies a superclass other than `Object`, the class still inherits `Object`. That's because the inheritance hierarchy eventually gets to a superclass that doesn't have an `extends` clause, and that superclass inherits `Object` and passes it down to all its subclasses.

Suppose you have these classes:

```
public class Manager extends SalariedEmployee...
public class SalariedEmployee extends Employee...
public class Employee extends Person...
public class Person...
```

Here the `Manager` class inherits the `Object` class indirectly because it inherits `SalariedEmployee`, which inherits `Employee`, which inherits `Person`, which inherits `Object`.

In Java, creating a class that doesn't inherit `Object` is not possible.

![](bbox=[0.12, 0.4, 0.22, 0.49])

# Object as a type

If you don't know or care about the type of an object referenced by a variable, you can specify its type as `Object`. The following example is perfectly legal:

```
Object emp = new Employee();
```

You can't do anything useful with the `emp` variable, however, because the compiler doesn't know that it's an `Employee`. If the `Employee` class has a method named `setLastName`, the following code doesn't work:

```
Object emp = new Employee(); // error: won't compile
emp.setLastName("Smith"); // error: won't compile
```

Because `emp` is an `Object`, not an `Employee`, the compiler doesn't know about the `setLastName` method.

Note that you could still cast the object to an `Employee`:

```
Object emp = new Employee();
((Employee)emp).setLastName("Smith"); // this works
```

But what's the point? You may as well make `emp` an `Employee` in the first place.

Declaring a variable, parameter, or return type as `Object` in certain situations, however, does make perfect sense. The Java API provides a set of classes