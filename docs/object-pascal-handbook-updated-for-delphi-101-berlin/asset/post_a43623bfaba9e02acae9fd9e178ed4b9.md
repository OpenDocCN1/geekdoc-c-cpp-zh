
## Compiler Generated Information

There is nothing you have to do to let the compiler add this extra information to your executable program (whatever its kind: application, library, package...). Just open a project and compile it. By default, the compiler generates Extended RTTI for all fields (including private ones) and for public and published methods and properties. You might be surprised by the fact that you get RTTI information for private fields, but this is required for dynamic operations like binary object serialization and tracing objects on the heap.

You can control the Extended RTTI generation according to a matrix of settings: On one axis you have the visibility and on the other the kind of member. The following table depicts the system default:

| | Field | Method | Property |
|---|---|---|---|
| Private | x | | |
| Protected | x | | |
| Public | x | x | x |
| Published | x | x | x |

Technically, the four visibility settings are indicated by using the following set type, declared in the System unit:

```
type
  TVisibilityClasses = set of (vcPrivate,
    vcProtected, vcPublic, vcPublished);
```

There are some ready to use constant values for this set indicating the default RTTI visibility settings applied to TObject and inherited by all other classes by default:

```
const
  DefaultMethodRttiVisibility = [vcPublic, vcPublished];
  DefaultFieldRttiVisibility = [vcPrivate..vcPublished];
  DefaultPropertyRttiVisibility = [vcPublic, vcPublished];
```

The information produced by the compiler is controlled by a new directive, $RTTI, which has a status indicating if the setting is for the given type or also for its descendants (EXPLICIT or INHERITED) followed by three specifiers to set the visibility for methods, fields, and properties. The default applied in the System unit is:

```
{$RTTI INHERIT
  METHODS(DefaultMethodRttiVisibility)
  FIELDS(DefaultFieldRttiVisibility)
  PROPERTIES(DefaultPropertyRttiVisibility)}
```

To completely disable the generation of extended RTTI for all of the members of your classes you can use the following directive:

```
{$RTTI EXPLICIT METHODS([]) FIELDS([]) PROPERTIES([])}
```

> **note** You cannot place the RTTI directive before the unit declaration, as it happens for other compiler directives, because it depends on settings defined in the System unit. If you do so, you'll receive an internal error message, which is not particularly intuitive. In any case, just move it after the unit statement.

When using this setting, consider it will be applied only to your code and a complete removal is not possible, as the RTTI information for the RTL and other library classes is already compiled into the corresponding DCUs and packages. Keep also in mind that the $RTTI directive doesn't cause any change on the traditional RTTI generated for published types: This is still produced regardless of the $RTTI directive.

> **note** The RTTI processing classes, available in the System.Rtti unit and covered in the coming section, hook to the traditional RTTI and its PTypeInfo structure.

What you can do with this directive is stop the Extended RTTI being generated for your own classes. At the opposite end of the scale, you can also increase the amount of RTTI being generated, including private and protected methods and properties, if you wish (although it doesn't make a lot of sense).

The obvious effect of adding Extended RTTI information to an executable file is that the file will grow larger (which has the main drawback of a larger file to distribute, as the extra loading time and memory footprint is not so relevant). Now you can remove the RTTI from the units of your program, and this might have a positive effect... if you decide you don't want to use RTTI in your code. RTTI is a powerful technique, as you'll see in this chapter, and in most cases it is worth the extra executable size.

## Weak and Strong Types Linking

What else could you do to reduce the size of the program? There is actually something you can do, even if its effect won't be big, it will be noticeable.

When evaluating the RTTI information available in the executable file, consider that what the compiler adds, the linker might remove. By default, classes and method not compiled in the program will not get the Extended RTTI (which would be quite useless), as they don't get the basic RTTI either. At the opposite end of the scale, if you want all Extended RTTI to be included and working, you need to link in even classes and methods you don't explicitly refer to in your code.

There are two compiler directives you can use to control the information being linked into the executable. The first, which is fully documented, is the $weakLinkRTTI directive. By turning it on, for types not used in the program, both the type itself and its RTTI information will be removed from the final executable.

Alternatively, you can force the inclusion of all types and their Extended RTTI using the $StrongLinkTypes directive. The effect on many programs is dramatic, with almost a two-fold increase in the program size.

## The RTTI Unit

If the generation of extended RTTI for all types is the first pillar for Reflection in Object Pascal, the second pillar is the ability to navigate this information in an easy and high level way, thanks to the System.Rtti unit. The third pillar, as we'll see later, is the support for custom attributes. But let me proceed one step at a time.

Traditionally, Object Pascal applications could (and still can) use the functions of the System.TypInfo unit to access the “published” run time type information. This unit defines several low-level data structures and functions (all based on pointers and records) with a couple of higher level routines to make things a little easier.

The rtti unit, instead, makes it very easy to work with the extended RTTI, providing a set of classes with proper methods and properties. To access the various objects, the entry point is the TRttiContext record structure, which has four methods to look for available types:

```
function GetType (ATypeInfo: Pointer): TRttiType; overload;
function GetType (AClass: TClass): TRttiType; overload;
function GetTypes: TArray<TRttiType>;
function FindType (const AQualifiedName: string): TRttiType;
```

As you can see you can pass a class, a PTypeInfo pointer obtained from a type, a qualified name (the name of the type decorated with the unit name, as in “System.TObject”), or retrieve the entire list of types, defined as an array of RTTI types, or more precisely as TArray<TRttiType>.

This last call is what I’ve used in the following listing, a simplified version of the code in the TypesList application project:

```
procedure TFormTypesList.btnTypesListClick(Sender: TObject);
var
  aContext: TRttiContext;
  theTypes: TArray<TRttiType>;
  aType: TRttiType;
begin
  theTypes := aContext.GetTypes;
  for aType in theTypes do
    if aType is InstanceType then
      Show(aType.QualifiedName);
  end;
```

The GetTypes method returns the complete list of data types, but the program filters only the types representing classes. There are about a dozen other classes representing types in the unit.

> **note** The Rtti unit refers to class types as “instances” or “instance types” (as in TRttiInstanceType). This is a bit confusing, as we generally use the terms instance to refer to an actual object.

The individual objects in the types list are of classes which inherit from the TRttiType base class. Specifically, we can look for the TRttiInstanceType class type, rewriting the code above as in the following modified snippet:

```
for aType in theTypes do
  if aType is TRttiInstanceType then
    Show(aType.QualifiedName);
```

The actual code of the demo is a little more complex, as it populates a string list first, sorts the elements, and then populates a ListView control, using BeginUpdate and EndUpdate for optimization, (and a try finally block around those to make sure the end operation is always performed):

```
var
  aContext: TRttiContext;
  theTypes: TArray<TRttiType>;
  sList: TStringList;
  aType: TRttiType;
  sTypeName: string;
begin
  ListView1.ClearItems;
  sList := TStringList.Create;
  try
    theTypes := aContext.GetTypes;
    for aType in theTypes do
      if aType is InstanceType then
        sList.Add(aType.QualifiedName);
    sList.Sort;
    ListView1.BeginUpdate;
    try
      for sTypeName in sList do
        (ListView1.Items.Add).Text := sTypeName;
    finally
      ListView1.EndUpdate;
```
