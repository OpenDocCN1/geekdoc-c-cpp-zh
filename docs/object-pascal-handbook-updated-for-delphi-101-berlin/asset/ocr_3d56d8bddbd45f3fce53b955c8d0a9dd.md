```
// initialize the array
SetLength (List, 10);
for I := Low (List) to High (List) do
  List [I] := I * 2;
  // call
X := Sum (List);
```

This is if you have a dynamic array. If you have a static array of the matching base type, you can also pass it to a functions expecting an open array parameter, or you can call the slice function to pass only a portion of the existing array (as indicated by its second parameter). The following snippet (also part of the OpenArray application project) shows how to pass a static array or a portion of it to the Sum function:

```
var
  List: array [1..10] of Integer;
  X, I: Integer;
begin
  // initialize the array
  for I := Low (List) to High (List) do
    List [I] := I * 2;

  // call
  X := Sum (List);
  Show (X.ToString);

  // pass portion of the array
  X := Sum (Slice (List, 5));
  Show (X.ToString);
```

# # Type-Variant Open Array Parameters

Besides these typed open array parameters, the Object Pascal language allows you to define type-variant or untyped open arrays. This special kind of array has an undefined number of elements, but also an undefined data type for those elements along with the possibility of passing elements of different types. This is one of the limited areas of the language that is not fully type safe.

Technically, the you can define a parameter of type array of const to pass an array with an undefined number of elements of different types to a function. For example, here is the definition of the Format function (we'll see how to use this function in Chapter 6, while covering strings, but I've already used it is some demos):

```
function Format (const Format: string;
  const Args: array of const): string;
```

The second parameter is an open array, which receives an undefined number of values. In fact, you can call this function in the following ways:

```
N := 20;
S := 'Total: ';
Show (Format ('Total: %d', [N]));
```