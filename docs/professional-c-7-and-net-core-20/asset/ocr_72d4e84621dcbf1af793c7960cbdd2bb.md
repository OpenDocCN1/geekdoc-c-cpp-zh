# # Tuples

Tuples allow combining objects of different types. Before C# 7, tuples have been part of the .NET Framework with the `Tuple` class. The members of the tuple can be accessed with `Item1`, `Item2`, `Item3`, and so on. In C# 7, tuples are part of the language, and you can define the names of the members:

```
In C# 6
var t1 = Tuple.Create(42, "aststring");
int i1 = t1.Item1;
string s1 = t1.Item2;
```

```
In C# 7
var t1 = (n: 42, s: "magic");
int i1 = t1.n;
string s1 = t1.s;
```

Other than that, the new tuples are value types (ValueTuple) whereas the `Tuple` type is a reference type. All the changes with tuples are covered in Chapter 13.

# ## Inferred Tuple Names

C# 7.1 extends tuples by automatically inferring tuple names, similar to anonymous types. With C# 7.0, the members of the tuple always need to be named. In case the tuple member should have the same name as the property or field you assign to it, with C# 7.1, if the name is not supplied, it has the same name as the assigned member:

```
In C# 7.0
var t1 = (FirstName: racer.FirstName, Wins: racer.Wins);
int wins = t1.Wins;
```

```
In C# 7.1
var t1 = (racer.FirstName, racer.Wins);
int wins = t1.Wins;
```

# ## Deconstructors

No, this is not a typo. Deconstructors are not destructors. A tuple can be deconstructed to separate variables, such as the following:

```
In C# 7
(int n, string s) = (42, "magic");
```

It's also possible to deconstruct a `Person` object, if a `Deconstruct` method is defined:

```
In C# 7
var p1 = new Person("Tom", "Turbo");
(string firstName, string lastName) = p1;
```

Deconstruction is covered in Chapter 13.