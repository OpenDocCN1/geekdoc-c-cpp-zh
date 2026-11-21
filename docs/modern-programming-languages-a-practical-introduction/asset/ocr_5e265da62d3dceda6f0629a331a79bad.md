```
Cylinder: INTEGER;
Track: INTEGER;
end case;
end record;
```

The first definition creates an enumerated type called DEVICE, and the second creates a record type called PERIPHERAL. A PERIPHERAL contains a member called Unit of type DEVICE. The value of Unit determines which of the union elements are present in the rest of the record. This is a bit safer than the C approach, since the language system can check, on any use of one of the union fields, that the value of the enumeration is appropriate for that use.

# Subtypes

Another way to construct a set is to specify some subset of an existing set. Similarly, some languages permit the definition of subtypes, whose elements are a subset of the elements of some existing type. Pascal has a specialized kind of subtype called a subrange. This Pascal fragment, for example, defines digit to be a subset of the integers:

```
type digit = 0..9;
```

Ada supports a somewhat more general kind of subtype. Recall the previous definition of the Ada record type PERIPHERAL. It was an example of a discriminated union, and it could have different fields depending on whether the peripheral in question was a PRINTER or a DISK. So the set PERIPHERAL includes some things that are printers and some things that are disks. Using subtyping, we can define a type that includes only those PERIPHERALs that are printers, like this:

```
subtype PRINTER_UNIT is PERIPHERAL (PRINTER);
```

Lisp supports a general kind of subtype, allowing any Lisp function to act as the predicate that selects members of the subtype. For example:

```
(declare (type (and integer (satisfies evenp)) x))
```

This declares the variable x to be an even integer. It says that the type of x is a subtype of integer, including only those elements of the integer set for which the function evenp returns true.

An obvious way to represent a subtype is to use the same representation that was used for the supertype. But it is also possible to optimize the representation for the subtype. For example, the Pascal type digit would fit in a single byte, and the Ada type PRINTER_UNIT would not need space for the fields that apply only to disks. (It might not even need to store the Unit field, since that must always have the value PRINTER.)