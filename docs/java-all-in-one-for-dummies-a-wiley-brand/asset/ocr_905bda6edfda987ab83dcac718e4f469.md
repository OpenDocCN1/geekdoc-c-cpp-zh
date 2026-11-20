The problem here isn't with declaring the variable b as a Ball; It's using the new keyword with the Ball class in an attempt to create a Ball object. Because Ball is an abstract class, you can use it to create an object instance.

You can create a subclass from an abstract class like this:

```
public class BaseBall extends Ball
{
   public int hit(int batSpeed)
   {
      // code that implements the hit method goes here
   }
}
```

When you subclass an abstract class, the subclass must provide an implementation for each abstract method in the abstract class. In other words, it must override each abstract method with a nonabstract method. (If it doesn't, the subclass is also abstract, so it can't be instantiated either.)

![](bbox=[0.13, 0.45, 0.2, 0.52])

Abstract classes are useful when you want to create a generic type that is used as the superclass for two or more subclasses, but the superclass itself doesn't represent an actual object. If all employees are either salaried or hourly, for example, it makes sense to create an abstract Employee class, and then use it as the base class for the SalariedEmployee and HourlyEmployee subclasses.

Here are a few additional points to ponder concerning abstract classes:

+   - Not all the methods in an abstract class have to be abstract. A class can provide an implementation for some of its methods but not others. In fact, even if a class doesn't have any abstract methods, you can still declare it as abstract. (In that case, the class can't be instantiated.)
+   - A private method can't be abstract. That makes sense, because a subclass can't override a private method, and abstract methods must be overridden.
+   - Although you can't create an instance of an abstract class, you can declare a variable by using an abstract class as its type. Then use the variable to refer to an instance of any of the subclasses of the abstract class.
+   - A class can't specify both abstract and final. That would cause one of those logical paradoxes that result in the annihilation of the universe. Well, ideally, the effect would be localized. But the point is that because an abstract class can be used only if you subclass it, and because a final class can't be subclassed, letting you specify both abstract and final for the same class doesn't make sense.

![](bbox=[0.11, 0.66, 0.18, 0.73])