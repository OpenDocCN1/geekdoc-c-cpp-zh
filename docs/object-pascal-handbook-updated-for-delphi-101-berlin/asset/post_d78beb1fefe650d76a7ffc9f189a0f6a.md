
How can we call the Eat method? We cannot apply it to an object of the TAnimal class. The statement

```
Show (MyAnimal.Eat);
```

generates the compiler error Field identifier expected.

To solve this problem, you can use a dynamic and safe type cast to treat the TAnimal object as a TCat or a TDog object, but this would be a very cumbersome and error-prone approach:

```
begin
  if MyAnimal is TDog then
    Show (TDog(MyAnimal).Eat)
  else if MyAnimal is TCat then
    Show (TCat(MyAnimal).Eat);
```

This code will be explained later in the section “Safe Type Cast Operators”. Adding the virtual method definition to the TAnimal class is a typical solution to the problem, and the presence of the abstract keyword favors this choice. The code above looks ugly, and avoiding such a code is precisely the reason for using polymorphism.

Finally notice that when a class has an abstract method, it is often considered to be an abstract class. However you can also specifically mark a class with the abstract directive (and it will be considered an abstract class even if it has no abstract methods). Again, in Object Pascal this won’t prevent you from creating an instance of the class, so in this language the usefulness of an abstract class declaration is quite limited.

## Sealed Classes and Final Methods

As I mentioned, Java has a very dynamic approach with late binding (or virtual functions) being the default. For this reason the language introduced concepts like classes you cannot inherit from (sealed) and methods you cannot override in derived classes (final methods, or non-virtual methods).

Sealed classes are classes you cannot further inherit from. This might make sense if you are distributing components (without the source code) or runtime packages and you want to limit the ability of other developers to modify your code. One of the original goals was also to increase runtime security, something you won’t generally need in a fully compiled language like Object Pascal.

Final methods are virtual methods you cannot further override in inherited classes. Again, while they do make sense in Java (where all methods are virtual by default and final methods are significantly optimized) they were adopted in C# where virtual functions are explicitly marked and are much less important. Similarly, they were added to Object Pascal, where they are rarely used.

In terms of syntax, this is the code of a sealed class:

```
type
  TDeriv1 = class sealed (TBase)
    procedure A; override;
  end;
```

Trying to inherit from it causes the error, “Cannot extend sealed class TDeriv1”.

This is the syntax of a final method:

```
type
  TDeriv2 = class (TBase)
    procedure A; override; final;
  end;
```

Inheriting from this class and overriding the A method causes the compiler error, “Cannot override a final method”.

## Safe Type Cast Operators

As we have seen earlier, the language type compatibility rule for descendant classes allows you to use a descendant class where an ancestor class is expected. As I mentioned, the reverse is not possible.

Now suppose that the TDog class has an Eat method, which is not present in the TAnimal class. If the variable MyAnimal refers to a dog, you might want to be able to call the function. But if you try, and the variable is referring to another class, the result is an error. By making an explicit typecase, we could cause a nasty run-time error (or worse, a subtle memory overwrite problem), because the compiler cannot determine whether the type of the object is correct and the methods we are calling actually exist.

To solve the problem, we can use techniques based on run-time type information. Essentially, because each object at runtime “knows” its type and its parent class. We can ask for this information with the `is` operator or using some of the methods of the TObject class. The parameters of the `is` operator are an object and a class type, and the return value is a Boolean:

```
if MyAnimal is TDog then
  ...
```

The `is` expression evaluates as True only if the MyAnimal object is currently referring to an object of class TDog or a type descendant from and compatible with TDog. This means that if you test whether a TDog object stored in a TAnimal variable is really a TDog object, the test will succeed. In other words, this expression evaluates as True if you can safely assign the object (MyAnimal) to a variable of the data type (TDog).

**note** The actual implementation of the is operator is provided by the InheritsFrom method of the TObject class. So you could write the same expression as MyAnimal.InheritsFrom(TDog). The reason to use this method directly comes from the fact that it can also be applied to class references and other special purpose types than don't support the is operator.

Now that you know for sure that the animal is a dog, you can use a direct type cast (that would in general be unsafe) by writing the following code:

```
if MyAnimal is TDog then
begin
  MyDog := TDog (MyAnimal);
  Text := MyDog.Eat;
end;
```

This same operation can be accomplished directly by another related type cast operator, as, which converts the object only if the requested class is compatible with the actual one. The parameters of the as operator are an object and a class type, and the result is an object “converted” to the new class type. We can write the following snippet:

```
MyDog := MyAnimal as TDog;
Text := MyDog.Eat;
```

If we only want to call the Eat function, we might also use an even shorter notation:

```
(MyAnimal as TDog).Eat;
```

The result of this expression is an object of the TDog class data type, so you can apply to it any method of that class. The difference between the traditional cast and the use of the as cast is that the second one checks the actual type of the object and raises an exception if the type is not compatible with the type you are trying to cast it to. The exception raised is EInvalidCast (exceptions are described in the next chapter).

**note** By contrast, in the C# language the as expression will return nil if the object is not type-compatible, while direct type cast will raise an exception. So basically the two operations are reversed compared to Object Pascal.

To avoid this exception, use the is operator and, if it succeeds, make a plain type-cast (in fact there is no reason to use is and as in sequence, doing the type check twice – although you’ll often see the combined use of is and as):

```
if MyAnimal is TDog then
  TDog(MyAnimal).Eat;
```

Both type cast operators are very useful in Object Pascal because you often want to write generic code that can be used with a number of components of the same type or even of different types. For example, when a component is passed as a parameter to an event-response method, a generic data type is used (`TObject`), so you often need to cast it back to the original component type:

```
procedure TForm1.ButtonClick(Sender: TObject);
begin
  if Sender is TButton then
end;
```

This is a common technique I'll use it in some later examples (events are introduced in Chapter 10).

The two type cast operators, `is` and `as`, are extremely powerful, and you might be tempted to consider them as standard programming constructs. Although they are indeed powerful, you should probably limit their use to special cases. When you need to solve a complex problem involving several classes, try using polymorphism first. Only in special cases, where polymorphism alone cannot be applied, should you try using the type conversion operators to complement it.

**note** The use of the type cast operators has a slight negative impact on performance, because it must walk the hierarchy of classes to see whether the typecast is correct. As we have seen, virtual method calls just require a memory lookup, which is much faster.

## Visual Form Inheritance

Inheritance is not only used in library classes or for the classes you write, but it's quite pervasive of the entire development environment based around Object Pascal. As we have seen, when you create a form in the IDE, this is an instance of a class that inherits from `TForm`. So any visual application has a structure based on inheritance, even in cases where you end up writing most your code in simple event handlers.

What is less known, though, even by more experienced developers, is that you can inherit a new form from one you've already created, a feature generally called _visual form inheritance_ (and something quite peculiar to Object Pascal development environment).

The interesting element here is you can visually see the power of inheritance in action, and directly figure out its rules! Is this useful also in practise? Well, it mostly
