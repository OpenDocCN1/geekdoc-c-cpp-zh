What differentiates an `int` from a class is how the type is created and then assigned. We'll have to go into detail a bit later when we would have a deeper understanding about data types, but for now, we'll consider an `int` as a fundamental type.

# ## 4.4.1.2 Value and Reference Types

Although we declared `class VeryVeryFirstClass` we have yet to give it anything to do. For now, there's nothing in `VeryVeryFirstClass`. Once we start adding features to `VeryVeryFirstClass` the task of assigning a value to the class becomes ambiguous. In context:

```
`VeryVeryFirstClass FirstClass = 1;//what should this do?`
```

What would that mean if `VeryVeryFirstClass` was a zombie? Is the `1` his name, how many hit points does he have, or what is his armor rating? Because C# can't be sure, the computer has no hope of making a guess.

This differentiates a `value type`, like an `int`, over a `reference type`, such as `MyClass`. However, before we go into a chapter about types we need to know more about classes, so we'll get back to the topic at hand.

Therefore, when creating a new instance of a reference type we need to use the form `new SomeClass ();` to assign a variable of type `SomeClass`. Thus, `MyClass myClass = new MyClass ();` is used to create a variable for `MyClass` and assign the variable `myClass` a new instance of the correct class. To make things clear, `int i` can be assigned in the exact same way we assign `myClass`.

```
`int i = new System.Int32();`
```

We can use the above statement if we want to make our `int` declarations look the same as our class declarations. This is unorthodox and unnecessary, but it's possible. It's important to know that things like this do exist and that C# is flexible enough to allow us to do this.

# ## 4.4.2 Adding Data Fields

A data field is any type of information that lives inside of a class. We'll cover what data type really means in Section 6.5.3 but for now we'll assume that data can be pretty much anything, including a number. When a class has data fields added to it, we're giving the class a place that holds onto information and allows the class to remember, or store, some data. For instance, were we to write a zombie for a game we'd need the zombie to know, or store, how many brains it has eaten, or how many whacks it has taken from the player.

```
```
class VeryVeryFirstClass
{
    int num;
}
```
```

To add a data field to `VeryVeryFirstClass` we use the same declaration as we would for any other variable. This should be obvious, but since we're writing a class inside of a class this might be a bit confusing. However, when this is declared as `int num;` we're not allowed to use it yet.

# ## 4.4.3 Access Modifiers and the Dot Operator

To talk to members of a class we use the `dot operator ()` to tell C# we want to access a member of a class. When a new data field is added to a class it's assigned a type and an identifier. The identifier turns into the word we use after the dot to request access to that data or function.