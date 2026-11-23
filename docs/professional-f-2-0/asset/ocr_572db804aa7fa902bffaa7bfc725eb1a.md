name or a return type, per se. This is because as written, the multi-case pattern match assumes that
in each case, we want to return a string and a System.Type tuple.

Fortunately, the multi-case active pattern doesn't require that each possibility return the same type;
it returns a Choice<> type, essentially creating a large tagged union type out of each of the potential
types returned by the individual matches. So we can have the Constructor tuple return just the
parameters to the constructor, and the Method tuple return the name, the return type, and the
parameters to the method.

```
let (|Property|Method|Field|Constructor|) (mi : MemberInfo) =
    if (mi :? FieldInfo) then
        FieldInfo(mi.Name, mi.FieldType)
    elif (mi :? MethodInfo) then
        let mi = (mi :> MethodInfo)
        Method(mi.Name, mi.ReturnType, mthi.GetParameters())
    elif (mi :? PropertyInfo) then
        let pi = (mi :> PropertyInfo)
        Property(pi.Name, pi.PropertyType)
    elif (mi :? ConstructorInfo) then
        let ci = (mi :> ConstructorInfo)
        Constructor(ci.GetParameters())
    else
        failwith "Unrecognized Reflection type"
```

This now gives us better data-extraction capabilities when displaying the individual parts of the
type:

```
let pt = (new Person("", "", 0)).GetType()
    let AllBindingFlags =
        BindingFlags.NonPublic ||| BindingFlags.Public |||
        BindingFlags.Instance ||| BindingFlags.Static
    for p in pt.GetMembers(AllBindingFlags) do
        match p with
        | Property(nm, ty) ->
            System.Console.WriteLine(
                "Found Property (0)", nm, ty)
        | Field(nm, ty) ->
            System.Console.WriteLine(
                "Found fd (1) (0)", nm, ty)
        | Method (m, rt, parms) ->
            System.Console.WriteLine(
                "Found mth (0) (0)...", m, rt)
        | Constructor(parms) ->
            System.Console.WriteLine("Found ctor")
```

The huge advantage to this approach, of course, is that as this code seeks to support additional
Reflection types (events, delegates, generics, and so on), the active-pattern can simply be extended to
add those additional types, and using them simply follows the traditional pattern-match style.

The multi-case active pattern is sometimes called data decomposition because it essentially allows
an object (in this case, a System.Type instance) to be broken down (decomposed) into its constituent
parts and processed.