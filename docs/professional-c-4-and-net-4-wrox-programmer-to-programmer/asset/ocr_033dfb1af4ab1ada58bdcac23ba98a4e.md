Notice that the casts that the compiler has supplied, which convert between base and derived class, do not actually do any data conversion on the object in question. All they do is set the new reference to refer to the object if it is legal for that conversion to occur. To that extent, these casts are very different in nature from the ones that you will normally define yourself. For example, in the SimpleCurrency example earlier, you defined casts that convert between a Currency struct and a float. In the float-to-Currency cast, you actually instantiated a new Currency struct and initialized it with the required values. The predefined casts between base and derived classes do not do this. If you actually want to convert a myBase instance into a real myDerived object with values based on the contents of the myBase instance, you would not be able to use the cast syntax to do this. The most sensible option is usually to define a derived class constructor that takes a base class instance as a parameter and have this constructor perform the relevant initializations:

```
```
class DerivedClass: BaseClass
{
    public DerivedClass(BaseClass rhs)
    {
        // initialize object from the base instance
    }
    // etc.
}
```
```

# Boxing and Unboxing Casts

The previous discussion focused on casting between base and derived classes where both participants were reference types. Similar principles apply when casting value types, although in this case it is not possible to simply copy references — some copying of data must take place.

It is not, of course, possible to derive from structs or primitive value types. Casting between base and derived structs invariably means casting between a primitive type or a struct and System.Object. (Theoretically, it is possible to cast between a struct and System.ValueType, though it is hard to see why you would want to do this.)

The cast from any struct (or primitive type) to object is always available as an implicit cast — because it is a cast from a derived to a base type — and is just the familiar process of boxing. For example, with the Currency struct:

```
```
Currency balance = new Currency(40, 0);
object baseCopy = balance;
```
```

When this implicit cast is executed, the contents of balance are copied onto the heap into a boxed object, and this implicit copy is what is set to this object. What actually happens behind the scenes is this: When the baseCopy object reference is set to this object, the .NET Framework implicitly supplied another (hidden) class, originally derived from the Currency struct, the same fields as the Currency struct, but it is a reference type, a boxed Currency class, which contains all the same fields as the Currency struct, but it is a reference type. This happens whenever you define a value type — whether it is a struct or enum, and similar boxed reference types exist corresponding to all the primitive value types of int, double, uint, and so on. It is not possible, or necessary, to gain direct programmatic access to any of these boxed classes in source code, but they are the objects that are working behind the scenes whenever a value type is cast to object. When you implicitly cast Currency to object, a boxed Currency instance gets instantiated and initialized with all the data from the Currency struct. In the preceding code, this is this boxed Currency instance that baseCopy will refer to. By these means, it is possible for casting from derived to base type to work syntactically in the same way for value types as for reference types.

Casting the other way is known as unboxing. Just as for casting between a base reference type and a derived reference type, it is an explicit cast because an exception will be thrown if the object being cast is not of the correct type:

```
```
object derivedObject = new Currency(40, 0);
object baseObject = new object();
Currency derivedCopy1 = (Currency)derivedObject; // OK
Currency derivedCopy2 = (Currency)baseObject; // Exception thrown
```
```