To continue with our example, we can use the following few statements to check if our overload is working.

```
Puzzle a = new Puzzle() { points = 1 };
Puzzle b = new Puzzle() { points = 7 };
bool c = a > b;
Debug.Log("a > b? " + c);
// a > b? False

bool d = a < b;
Debug.Log("a < b? " + d);
// a < b? True
```

The initialization of the Puzzle sets points for a to 1 and b to 7. Then Puzzle object a does indeed have fewer points than Puzzle b. In this if statement, we do get a is not greater than b, and a is less than b. However, you decide to use overloaded operators is left to how you've decided to work with your classes. In many cases, if you find yourself comparing a few variables between two objects of the same class to execute some block of code, then you should consider using an operator overload. Likewise, if you find yourself adding multiple things together using the + for multiple attributes, then that's another candidate for an overload.

# 6.22.4 What We've Learned

With all of what we just learned, you should be able to see how overriding less than < and greater than > can be useful in terms of sorting. You'd be able to make a sort based on specific properties between classes. Comparing distances and threat levels can be a very interesting behavior.

Some of what we're doing here is a bit awkward and mostly contrived. In general, greater than > and less than < should be used to compare more numeric values. In the above code, comparing two zombies directly is misleading. Are we comparing size, armor, and number of brains eaten? It's impossible to know with the operator alone. In this case, a.armor > b.armor would make far more sense.

It's important to always leave the code in a readable state. Simply comparing two classes against one another makes it impossible to know exactly what it is we're comparing. This also goes for any other math operator. In general, math operations are best suited for numbers, not zombies.

# 6.23 Controlling Inheritance

Understanding the details of inheritance is key to using any object-oriented programming (OOP). Polymorphism, specialization, and encapsulation are considered the three pillars of OOP. Polymorphism is related to how classes inherit traits from one another. To be fair, some consider inheritance as a pillar on its own.

If someone needs to add behaviors to a class, but you require something like movement to remain consistent between all characters in your game, then you'll have to implement various systems to keep people from breaking your code. A sealed class, often referred to as a final class, cannot be inherited from. This sort of data ends the line as far as inheritance is concerned. This class is used when you want to finalize a class and prevent any further inheritance.

The common metaphor used to describe inheritance is a family tree; however, what more closely describes class inheritance is biological classification or scientific taxonomy. This is a system to organize and categorize organisms into groups such as species, family, and class. Each category is a taxonomic rank.