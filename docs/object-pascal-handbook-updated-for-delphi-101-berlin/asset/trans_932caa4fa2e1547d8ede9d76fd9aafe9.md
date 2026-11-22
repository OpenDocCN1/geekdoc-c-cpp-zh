

| 方法 | 传统风格 | ARC 风格 |
|---|---|---|
| 调用 Free 方法 | 调用 Free 会调用对象的 Destroy 析构函数（除非对该对象的引用之前已设置为 nil）。 | 调用 Free 将对该对象的引用赋值为 nil。这会导致对象的引用计数减少。如果引用计数减少到零，对象将自动被销毁。 |
| 调用 dispose of 方法 | 与调用 Free 相同。 | 强制执行析构函数代码，而不删除对象或减少引用计数。 |
| 将引用赋值为 nil | 什么都不做，意味着对象不会以任何方式被销毁。 | 减少引用计数，可能会销毁对象。 |
| 调用 FreeAndNil 过程 | 既执行销毁对象（Free）的操作，也执行将引用设置为 nil 的操作（部分防止后续操作）。 | 与设置为 nil 或调用 Free 相同（在 ARC 下实际上是同一件事）。 |

## Weak References

Another very important concept for Automatic Reference Counting (ARC) is the role of weak references. One issue with reference counting models, is that if two objects refer to one another they form a circular reference, and their reference count will basically never get to zero. Weak references offer a mechanism to break these cycles, allowing you to define a reference that doesn't increase the reference count.

Suppose that two objects refer to each other using one of their fields, and an external variable refers to the first. The reference count of the first object will be 2 (the external variable, and the field of the second object): while the reference count of the second object is 1 (the field of the first object). Figure 13-2 depicts this scenario.

### Figure 13.2: References among objects can form cycles, something weak references account for.

![](img/47bdac4d840fa912ac17517f9e6c54fe_367_0.png)

Now, as the external variable goes out of scope, the two objects’ reference count remains 1, and they’ll remain in memory indefinitely. To solve this type of situation, you should break the circular references, something far from simple, given that you don’t know when to perform this operation (it should be performed when the last external reference goes out of scope, a fact of which the objects have no knowledge). The solution to this situation, and many similar scenarios, is to use a weak reference. As mentioned, a weak reference is a reference to an object that doesn’t increase its reference count. Technically you define a weak reference by applying the [weak] attribute to it.

> **注意** 属性是第 16 章中介绍的高级 Object Pascal 语言特性。简而言之，它们是一种向符号添加运行时信息的方法，以便外部代码可以确定如何处理它。

Given the previous scenario, if the reference from the second object back to the first one is weak, as the external variable goes out of scope, both objects will be destroyed.

### Figure 13.3: The references cycle in Figure 13.2, broken using a weak reference (dotted line).

![](img/47bdac4d840fa912ac17517f9e6c54fe_367_1.png)

Let’s look at this simple situation in code:

```
type
  TMyComplexClass = class;
  TMySimpleClass = class
    private
    [weak] FOwnedBy: TMyComplexClass;
  public
    constructor Create();
    destructor Destroy () override;
    procedure DoSomething( bRaise: Boolean = False);
  end;

  TMyComplexClass = class
  private
    fSimple: TMySimpleClass;
  public
    constructor Create();
    destructor Destroy () override;
    class procedure CreateOnly();
  end;
```

Here the constructor of the “complex” class creates an object of the other class:

```
constructor TMyComplexClass.Create;
begin
  inherited Create;
  fSimple := TMySimpleClass.Create;
  FSimple.FOwnedBy := self;
end;
```

Remember that the FOwnedBy field is a weak reference, so it doesn’t increase the reference count of the object it refers to, in this case the current object (self). Given this class structure, we can write:

```
class procedure TMyComplexClass.CreateOnly;
var
  MyComplex: TMyComplexClass;
begin
  MyComplex := TMyComplexClass.Create;
  MyComplex.fSimple.DoSomething;
end;
```

This will cause no memory leak, as long as the weak reference is properly used.

## Weak References Are Managed

A very important element of the ARC model is that weak references are managed. In other words, the system keeps a list of the weak references in memory, and when an object is destroyed it checks if there is a weak reference referring to it, and marks it accordingly. This means weak references have a runtime cost, but on the other hand doing the same cross checks manually in code would likely be even more expensive.

The good thing about having managed weak references, compared to traditional ones, is that you can check if a reference is still valid or not (meaning the object it is referring to has been destroyed). When you are using a weak reference, you shouldn’t test if it nil. What you can do is to assign the weak reference to a strong reference first (which introduces some checks behind the scenes), and then check the strong reference value. As an example, given the FOwnedBy weak reference above, you could write:

```
var
  TheOwner: TMyComplexClass; // strong reference alias
begin
  TheOwner := FOwnedBy;
  if TheOwner <> nil then
    TheOwner.ClassName; // safe to use
end;
```

## Checking for Cycles

If you are in doubt whether a given set of cross references among a few objects can cause a cycle, there is a little function that might help you figure out how your application behaves. This is a function of the system classes unit and it is called CheckForCycles:

```
procedure CheckForCycles(const Obj: TObject);
  const PostFoundCycles: TPostFoundCycleProc; overload;
procedure CheckForCycles(const Intf: IInterface;
  const PostFoundCycles: TPostFoundCycleProc; overload;
```

This is not a function you'd generally use in your final code, but only for testing purposes during development and debugging. The second parameter of the procedure is an anonymous method (see Chapter 14 for more information) receiving as parameter the object's class, its memory address, and a stack with the objects in the cycle. This is a rather basic example of its usage, based on the class described earlier after removing the weak reference (with the weak reference, there is no cycle, of course):

```
var
  MyComplex: TMyComplexClass;
begin
  MyComplex := TMyComplexClass.Create;
  MyComplex.FSimple.DoSomething;
  CheckForCycles(MyComplex,
  procedure (const ClassName: string; Reference: IntPtr;
    const Stack: TStack<IntPtr>)
  begin
    Log('Object ' + IntToHex(Reference, 8) +
      ' of class ' + ClassName + ' has a cycle');
  end;
```

We'll have another look at weak references when discussing components ownership in Chapter 17.

## The Unsafe Attribute

There are some very specific circumstances (for example, during the creation of an instance) in which a function might return an object with a reference count set to zero. In this case, in order to avoid the compiler deleting the object right away (before it has a chance to be assigned to a variable, which would increase its reference count to 1), we have to mark the object as “unsafe”.

The implication here is that its reference count has to be temporarily ignored, to make the code “safe”. This behavior is accomplished by using a new specific attribute, “[unsafe]”, a feature you should need only in very specific circumstances. This is the syntax:

```
var [Unsafe] Obj1: TObject;
[Result: Unsafe] function GetObject: TObject;
```

The use of this attribute can make sense when implementing construction patterns, like the factory pattern, in general purpose libraries.

There is, however, also a more general scope for the unsafe attribute and unsafe references under ARC compilers. With this attribute references behave basically as traditional non-reference-counted references of the Delphi world. No increase or decrease of the reference count happens when an unsafe reference is assigned an object or goes out of scope. No check for zero references is performed. Just like with a “good old” Delphi reference.

> **注意** 同样，混合使用 unsafe 和 ARC 引用可能会让你陷入一些棘手的场景，这或多或少就像在 Windows 编译器上混合使用接口和对象引用一样。

Does this mean developers should scrap ARC and go for the traditional model? To me this does make sense in some very specific scenarios, in which another memory management model is already in action. In general, ARC is a very powerful and complete model I recommend understanding and embracing, rather than fighting. Make sure you learn your options, and then make a decision, rather than taking a shortcut to the scenario you know from the past.

Consider also that Delphi’s RTL and FireMonkey libraries embrace and use ARC and weak references on mobile.

