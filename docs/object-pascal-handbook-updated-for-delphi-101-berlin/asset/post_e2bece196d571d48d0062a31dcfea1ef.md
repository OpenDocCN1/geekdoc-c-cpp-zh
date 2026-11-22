
While that is a rather extreme corner case (probably only worth doing for some large memory structures) you can override these methods to count the number of objects of a given class that are created and destroyed, calculate the number of active instances, and at the end check that the count goes to zero as expected.

## Writing Robust Applications

In this chapter and in many previous chapters of this section, I have covered quite a few techniques focused on writing robust applications and properly managing memory allocation and deallocation.

In this final section of a chapter focused on memory management, I decided to list a few slightly more advanced topics, that augment the earlier coverage. Even if using try-finally blocks and calling destructors have already been covered, the scenarios highlighted here are slightly more complex and involve using multiple language features together.

This is not really an advanced section, but something all Object Pascal developers should really master to be able to write robust applications. Only the last sub-section on pointers and object references is definitely more advanced in scope as it delves into the internal in-memory structure of an object and a class reference.

## Constructors, Destructors, and Exceptions

Constructors and destructors can often be a source of problems within applications. Virtual constructors must invariably call their base class constructor first. Destructors should generally call their inherited last, instead.

> note To follow what is good coding practice, you should generally add a base class constructor call in every constructor of your Object Pascal code, even if this is not compulsory and the extra call might be useless (like when calling TObject.Create).

In this section I want to specifically focus on what happens when a constructor fails in a classic scenario like:

```
myObj := TMyClass.Create;
try
  myObj.DoSomething;
finally
  myObj.Free;
end;
```

If the object is created and assigned to the myObj variable, the finally block takes care of destroying it. But if the Create call raises an exception, the try-finally block is not entered (*and this is correct*). When a constructor raises an exception, the corresponding destructor code is *automatically executed* on what might be a partially initialized object. If the constructor creates two sub-objects, for example, those need to be cleared invoking the matching destructor. However this can lead to potential trouble if in the destructor you presume the object was fully initialized.

This is not simple to understand in theory, so let's look to a practical demo in code. The SafeDestructor application project contains a class with a constructor and a destructor that will be generally correct... unless the constructor itself fails:

```
type
  TUnsafeDestructor = class
    private
      alist: TList;
    public
      constructor Create (positiveNumber: Integer);
      destructor Destroy; override;
  end;

constructor TUnsafeDestructor.Create(positiveNumber: Integer);
begin
  inherited Create;

  if positiveNumber <= 0 then
    raise Exception.Create ('Not a positive number');

  alist := TList.Create;
end;

destructor TUnsafeDestructor.Destroy;
begin
  alist.Clear;
  alist.Free;
  inherited;
end;
```

The problem is that in cases where the object has been fully created, the destructor works correctly, but if it is executed when the alist field is still set to nil, the Clear call will raise an "Access violation" exception.

The safe way to write the same code is the following:

```
destructor TUnsafeDestructor.Destroy;
begin
  if assigned (alist) then
    alist.Clear;
  alist.Free;
  inherited;
end;
```

And the moral of the story, again, is never to take for granted in a destructor that the corresponding constructor has fully initialized the object. You can make this assumption for any other method but not for the destructor.

## Nested Finally blocks

Finally blocks are probably the most important and common technique to make your programs safe. I don't think this is an advanced topic, but do you use finally all over the place or not? And do you use it properly in border cases, such as nested operations, or do you combine multiple finalizations in a single finally block? This is a far from perfect code example:

```
procedure TForm1.btnTryFClick(Sender: TObject);
var
  a1, a2: TClass;
begin
  a1 := TClass.Create;
  a2 := TClass.Create;
  try
    a1.whatever := 'one';
    a2.whatever := 'two';
  finally
    a2.Free;
    a1.Free;
  end;
end;
```

This is a safer version of the same code (again from the SafeCode application project):

```
procedure TForm1.btnTryFClick(Sender: TObject);
var
  a1, a2: TClass;
begin
  a1 := TClass.Create;
  try
    a2 := TClass.Create;
    try
      a1.whatever := 'one';
      a2.whatever := 'two';
    finally
      a2.Free;
    end;
  finally
    a1.Free;
  end;
end;
```

## Dynamic Type Checking

Dynamic casting operations between types in general, and class types in particular is another possible source of pitfalls. Particularly if you don't use the `is` and `as` operators and simply do _hard_ casts. Every direct typecast is, in fact, a potential source of error (unless it follows an `is` check).

Typecasting from object to pointers, to and from class references, from objects to interfaces, to and from strings is potentially very dangerous, but in some special circumstances hard to avoid. For example, you might want to save the object reference in the `Tag` property of a component. Another case is, when you save objects in a list of pointers, an old-fashioned `TList` (rather than a type-safe generic list, covered in the next chapter). This is a quite stupid example:

```
procedure TForm1.btnCastClick(Sender: TObject);
var
  list: TList;
begin
  list := TList.Create;
  try
    list.Add(Pointer(Sender));
    list.Add(Pointer(23422));
    // direct cast
    TButton(list[0]).Caption := 'ouch';
    TButton(list[1]).Caption := 'ouch';
  finally
    list.Free;
  end;
end;
```

Running this code will generally cause an access violation.

> note I wrote _generally_ because when you access memory at random you never know the actual effect. At times programs simply overwrite memory without causing an immediate error... but you'll have a hard time later on figuring out why some other data got corrupted.

You should avoid similar situations whenever possible, but if you happen to have no alternative what can you do to fix this code? The natural approach would be to use either an `as` safe cast or an `is` type check, like in the following snippets:

```
// as cast
(TObject(list[0] as TButton).Caption := 'ouch';
(TObject(list[1] as TButton).Caption := 'ouch';
// is cast
if TObject(list[0]) is TButton then
  TButton(list[0]).Caption := 'ouch';
if TObject(list[1]) is TButton then
  TButton(list[1]).Caption := 'ouch';
```

However, this is *not* the solution, you'll continue to get *Access violations*. The problem is that both `is` and `as` end up calling `TObject.InheritsFrom`, a difficult operation to perform on a number!

The solution? The real solution is to avoid similar situations in the first place (that type of code honestly makes little sense), using a `TObjectList` or some other safe technique (again, see the next chapter for generic container classes). If you are really in low-level hacks and like *playing with pointers*, you can try to figure out whether a given "numeric value" is really a reference to an object or not. This is not a trivial operation, though. There is an interesting side to it, which I'm taking as the excuse for this demo to explain you the internal structure of an object... and of a class reference.

## Is this Pointer an Object Reference?

*This section explains the internal structure of objects and class references, and goes way beyond the level of the discussion in most of this book. Still, it can provide the more experts readers with some interesting insights, so I decided to keep this material that I wrote in the past for an advanced paper on memory management. Notice also that the specific implementation below is really Windows specific, in terms of memory checks.*

There are times when you have pointers around. A pointer is just a numeric value referring to the physical memory location of some data. These pointers might actually be references to objects, and you generally know when they are and use them as such. But every time you do a low-level cast you are really on the verge of screwing up an entire program. There are techniques, to make this type of pointer management a little safer, even if not 100 percent guarantee them.

The starting point you might want to consider before working with a pointer is whether it is actually a legal pointer or not. The `Assigned` function only checks whether a pointer is not `nil`, which doesn't help in this case. However, the little-known `FindHInstance` function of the Object Pascal RTL (in the `System` unit, available on the Windows platform) returns the base address of the heap block including the object passed as parameter, or zero if the pointer refers to an invalid page (preventing rather infrequent but extremely hard to track memory page errors). If you take a number almost at random, it is likely it won't refer to a valid memory page.

This is a good starting point, but we can do better, as this won't help if the value is a string reference or any other valid pointer and not an object reference. Now how do you know if a pointer is actually a reference to an object? I've come up with the following empirical test. The first 4 bytes of an object are the pointer to its class. If you
