patible only if they are of the same data type, or (to be more precise) if their data type has the same name and their definition comes from the same unit.

There is an important exception to this rule in the case of class types. If you declare a class, such as TAnimal, and derive from it a new class, say TDog, you can then assign an object of type TDog to a variable of type TAnimal. That is because a dog is an animal! So, although this might surprise you, the following constructor calls are both legal:

```
var
  MyAnimal11, MyAnimal12: TAnimal;
begin
  MyAnimal11 := TAnimal.Create;
  MyAnimal12 := TDog.Create;
```

In more precise terms, you can use an object of a descendant class any time an object of an ancestor class is expected. However, the reverse is not legal; you cannot use an object of an ancestor class when an object of a descendant class is expected. To simplify the explanation, here is again in code terms:

```
MyAnimal := MyDog; // This is OK
MyDog := MyAnimal; // This is an error!!!
```

In fact, while we can always say that a dog is an animal, we cannot assume that any given animal is a dog. This might be true at times, but not always. This is quite logical, and the language type compatibility rules follow this same logic.

Before we look at the implications of this important feature of the language, you can try out the AnimalSl application project, which defines the two simple TAnimal and TDog classes, inheriting one from the other:

```
type
  TAnimal = class
    public
      constructor Create;
      function GetKind: string;
    private
      FKind: string;
  end;

  TDog = class (TAnimal)
    public
      constructor Create;
  end;
```

The two Create methods simply set the value of FKind, which is returned by the GetKind function.

The form of this example, shown in Figure 8.2, has two radio buttons (hosted by a panel) to pick an object of one or the other class. This object is stored in the private field MyAnimal of type TAnimal. An instance of this class is created and initialized