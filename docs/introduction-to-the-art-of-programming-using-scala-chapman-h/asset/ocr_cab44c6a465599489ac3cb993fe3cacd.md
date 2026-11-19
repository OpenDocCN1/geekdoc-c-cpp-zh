# 5.7 type Declarations

Scala provides a mechanism that allows you to provide alternate names for types. This can provide significant power when combined with concepts like abstraction that we will cover later in the book. However, for now, it can be used to help give you short meaningful names for tuple types that you use commonly.

The syntax of a type declaration begins with the keyword type. This is followed by the name you want to give to use. As with other names, you should pick something that is meaningful to you so that when you are reading through code, having this name helps it to make more sense. Unlike var, val, and def, it is the general style for type names to being with capital letters. You have probably noticed that the names of all the types we have encountered so far, like Int and Double, start with capital letters. This is a style choice, not something that Scala enforces, but it is highly recommended that you follow it. After the name is a equals sign and then the type you are giving a new name to.

As an example of this, you might put something like the following at the top of a script if you were going to write a lot of functions dealing with vectors in 3-D.

```
type Vect = (Double, Double, Double)
```

In the rest of your code, you could refer to the type Vect instead of having to type out (Double, Double, Double). This does not change how you interact with the tuple. You would still use the methods _1, _2, and _3 or a val with a tuple pattern to get the values out of the Vect.

There can even be a value to using a type declaration to give a different name to a standard type like Int like this.

```
type Counter = Int
```

If you carefully use the Counter type through your program in places that call for it, you can easily change the size of the integer type that is being used. If you find that you need your counters to be able to go over Int.MaxValue, you can switch to using a Long. On the other hand, if your counters are always small and you have a need to save memory, you could consider going down to a Short. This type of usage is not common is Scala, but it is used significantly in C when writing libraries so that it is easy to modify types to fit the platform you are compiling for.

# 5.8 Putting it Together

In the last chapter we also wrote conditional code for calculating the admission cost to the theme park. This makes a good example of a function as well. Here is that converted to a function.

```
def entryCost(age:Int, cooler:Boolean, waterPark:Boolean): Double = {
(if(age<13 || age>65) 20 else 35) +
(if(cooler) 5 else 0) +
(if(waterPark) 10 else 0
}
```