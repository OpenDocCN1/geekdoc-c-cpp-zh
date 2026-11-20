A quick copy/paste and a replacement of less than < to greater than > is all it takes to allow us to use the less than < and greater than > overload. In our Start () function, we can use the following few statements to check if our overload is working.

```
```
Zombie a = new Zombie();
Zombie b = new Zombie();
a.damage = 9;
if (a < b)
{
    Debug.Log("a has less damage!");
}
```
```

If the default initialization of the zombie's health is set to 10, then Zombie a does indeed have less damage left than Zombie b. In this if statement, we do get the “a has less damage!” printed to our Console panel. Does that mean that he’s more dead than Zombie b? I guess this question is left to the designer on what to do with this information.

However you decide to use overloaded operators is left to how you’ve decided to work with your classes. In many cases, if you find yourself comparing a few variables between two objects of the same class to execute some block of code, then you should consider using an operator overload. Likewise, if you find yourself adding multiple things together using the + for multiple attributes, then that’s another candidate for an overload.

# ## 6.22.4 What We’ve Learned

With all of what we just learned, you should be able to see how overriding less than < and greater than > can be useful in terms of sorting. You’d be able to make a sort based on specific properties between classes. Comparing distances and threat levels can be a very interesting behavior.

Some of what we’re doing here is a bit awkward and mostly contrived. In general, greater than > and less than < should be used to compare more numeric values. In the above code, comparing two zombies directly is misleading. Are we comparing size, armor, and number of brains eaten? It’s impossible to know with the operator alone. In this case, a.armor > b.armor would make far more sense.

It’s important to always leave the code in a readable state. Simply comparing two classes against one another makes it impossible to know exactly what it is we’re comparing. This also goes for any other math operator. In general, math operations are best suited for numbers, not zombies.

# ## 6.23 Controlling Inheritance

Dealing with various uses for inheritance is key to using any OOP. The key features for OOP include keeping control over each inherited object. Some features should not be directly overridden. It’s up to you to decide on how this is maintained, but once you’re working in a group, this control is going to be lost.

If someone needs to add behaviors to a class, but you require something like movement to remain consistent between all classes, then you’ll have to implement various systems to keep people from breaking your code. Sealed class, often referred to as a final class, cannot be inherited from. This sort of data ends the line as far as inheritance is concerned. This class is used when you want to finalize a class and prevent any further inheritance.

Class inheritance works by layering changes on top of a base class. Each layer can either add new functions or modify functions that are inherited from its base. In general, all of the functions found in the base class are going to exist in any class inheriting from it.

The common metaphor used to describe inheritance is a family tree; however, what more closely describes class inheritance is biological classification or scientific taxonomy. This is a system to organize and categorize organisms into groups such as species, family, and class. Each category is a taxonomic rank.