inheritance) classes that support the same interface and can therefore be used interchangeably in templated code that uses that common interface. The LSP applies to this form of substitutability just as much as it does to other forms. In this context, for example, “X Is-A Y”—or, “X Is-Substitutable-For-A Y”—communicates that templated code that accepts objects of type Y will also accept objects of type X because both X and Y support the same interface. For an enjoyable treatise on substitutability, a good place to begin is Kelvin Henney’s article “Substitutability” [Henne00].

Clearly, both kinds of substitutability depend on the context in which the objects are actually used, but the point is that Is-A can be implemented in different ways. So, as it turns out, can Is-Implemented-In-Terms-Of, as we shall now see.

# 1. What is Is-Implemented-In-Terms-Of mean?

An equally common code relationship is Is-Implemented-In-Terms-Of, or IIITO for short. A type T IIITO another type U if T uses U in its implementation in some form. Saying “uses... in some form” certainly leaves a lot of latitude, and this can run the gamut from T being an adapter or proxy or wrapper for U, to T simply using U incidentally to implement some details of T’s own services.

Typically “T IIITO U” means that either T Has-A U, as shown in Example 23-1(a):

```
// Example 23-1(a): “T IIITO U” using Has-A
//
class T
{
  // ...
private:
  U* u_;    // or by value or by reference
};
```

or that T is derived from U nonpublicly, as shown in Example 23-1(b):14

```
// Example 23-1(b): “T IIITO U” using derivation
//
class T : private U
{
  // ...
};
```

This brings us to the natural questions: When we have a choice, which is the better way to implement IIITO? What are the trade-offs? When should we consider using each one?