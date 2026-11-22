
```
procedure One (S: string); reintroduce; overload;
end;
```

You can find this code in the ReintroduceTest application project and experiment with it further.

> note A scenario in which the reintroduce keyword is used is when you want to add a custom Create constructor to a component class, that already inherits a virtual Create constructor from the TComponent base class.

## Inheritance and Constructors

As we have seen, you can use the inherited keyword to invoke same name method (or also a different method) in a method of a derived class. The same is also true for constructors. While in other languages like C++, C# or Java, the call to the base class constructor is implicit and compulsory (when you have to pass parameters to the base class constructor), in Object Pascal calling a base class constructor is not strictly required.

In most cases, however, manually calling the base class constructor is extremely important. This is the case, for example, for any component class, as the component initialization is actually done at the TComponent class level:

```
constructor TMYComponent.Create (Owner: TComponent);
begin
  inherited Create (Owner);
  // specific code...
end;
```

This is particularly important because for components Create is a virtual method. Similarly for all classes, the Destroy destructor is a virtual method and you should remember calling inherited in it.

One question remains: If you are creating a class, which only inherits from TObject, in its constructors do you need to call the base TObject.Create constructor? From a technical point of view, and answer is “no” given that constructor is empty. However, I consider it’s a good habit to always call the base class constructor, no matter what. If you are a performance maniac, however, I’ll concede this can needlessly slow down your code... by a completely unnoticeable fraction of microsecond.

Jokes aside, there are good reasons for both approaches, but particularly for a beginner with the language I recommend always calling the base class constructor as good programming habit, promoting safer coding.

## Virtual versus Dynamic Methods

In Object Pascal, there are two different ways to activate late binding. You can declare a method as virtual, as we have seen before, or declare it as dynamic. The syntax of these two keywords is exactly the same, and the result of their use is also the same. What is different is the internal mechanism used by the compiler to implement late binding.

Virtual methods are based on a virtual method table (or VMT, but colloquially also known as a vtable). A virtual method table is an array of method addresses. For a call to a virtual method, the compiler generates code to jump to an address stored in the nth slot in the object's virtual method table.

Virtual method tables allow fast execution of the method calls. Their main drawback is that they require an entry for each virtual method for each descendant class, even if the method is not overridden in the subclass. At times, this has the effect of propagating virtual method table entries throughout a class hierarchy (even for methods that aren't redefined). This might require a lot of memory just to store the same method address a number of times.

Dynamic method calls, on the other hand, are dispatched using a unique number indicating the method. The search for the corresponding function is generally slower than the simple one-step table lookup for virtual methods. The advantage is that dynamic methods entries only propagate in descendants when the descendants override the method. For large or deep object hierarchies, using dynamic methods instead of virtual methods can result in significant memory savings with only a minimal speed penalty.

From a programmer's perspective, the difference between these two approaches lies only in a different internal representation and slightly different speed or memory usage. Apart from this, virtual and dynamic methods are the same.

Now having explained the difference between these two models, it is important to underline that in the largest number of cases, application developers use virtual rather than dynamic.

## Message Handlers on Windows

When you are building applications for Windows, a special purpose late-bound method can be used to handle a Windows system message. For this purpose Object Pascal provides yet another directive, message, to define message-handling methods, which must be procedures with a single var parameter of the proper type. The message directive is followed by the number of the Windows message the method wants to handle. For example, the following code allows you to handle a user-defined message, with the numeric value indicated by the wm_User Windows constant:

```
type
  TForm1 = class(TForm)
  ...
  procedure wmUser (var Msg: TMessage); message wm_User;
  end;
```

The name of the procedure and the actual type of the parameters are up to you, as long as the physical data structure matches the Windows message structure. The units used to interface with the Windows API include a number of predefined record types for the various Windows messages. This technique can be extremely useful for veteran Windows programmers, who know all about Windows messages and API functions, but it absolutely not compatible with other operating systems (like OS X, iOS, and Android).

## Abstracting Methods and Classes

When you are creating a hierarchy of classes, at times it is difficult to determine which is the base class, given it might not represent an actual entity, but only be used to hold some shared behavior. An example would be an animal base class for something like a cat or a dog class. Such class for which you are not expected to create any object is often indicated as an abstract class, because it has no concrete and complete implementation. An abstract class can have abstract methods, methods that don't have an actual implementation.

### Abstract Methods

The abstract keyword is used to declare virtual methods that will be defined only in subclasses of the current class. The abstract directive fully defines the method; it is not a forward declaration. If you try to provide a definition for the method, the compiler will complain.

In Object Pascal, you can create instances of classes that have abstract methods. However, when you try to do so, the compiler issues the warning message: Constructing instance of <class name> containing abstract methods. If you happen to call an abstract method at run time, Delphi will raise a specific runtime exception.

> note C++, Java, and other languages use a more strict approach: in these languages, you cannot create instances of abstract classes.

You might wonder why you would want to use abstract methods. The reason lies in the use of polymorphism. If class `TAnimal` has the `virtual abstract` method `Voice`, every subclass can redefine it. The advantage is that you can now use the generic `MyAnimal` object to refer to each animal defined by a subclass and invoke this method. If this method was not present in the interface of the `TAnimal` class, the call would not have been allowed by the compiler, which performs static type checking. Using a generic `MyAnimal` object, you can call only the method defined by its own class, `TAnimal`.

You cannot call methods provided by subclasses, unless the parent class has at least the declaration of this method—in the form of an abstract method. The next application project, Animals3, demonstrates the use of abstract methods and the abstract call error. Here are the interfaces of the classes of this new example:

```
type
  TAnimal = class
  public
    constructor Create;
    function GetKind: string;
    function Voice: string; virtual; abstract;
  protected
    kind: string;
  end;

  TDog = class (TAnimal)
  public
    constructor Create;
    function Voice: string; override;
    function Eat: string; virtual;
  end;

  TCat = class (TAnimal)
  public
    constructor Create;
    function Voice: string; override;
  end;
```

The most interesting portion is the definition of the class `TAnimal`, which includes a `virtual abstract` method: `Voice`. It is also important to notice that each derived class overrides this definition and adds a new virtual method, `Eat`. What are the implications of these two different approaches? To call the `Voice` function, we can simply write the same code as in the previous version of the program:

```
Show (MyAnimal.Voice);
```
