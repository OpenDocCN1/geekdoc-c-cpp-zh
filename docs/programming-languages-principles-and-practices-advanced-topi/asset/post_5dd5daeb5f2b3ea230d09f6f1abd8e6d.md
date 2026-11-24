
then the call max(2,3) is ambiguous because of the possible implicit conversions from int to double (which could be done either on the first or second parameter). If implicit conversions were not allowed, then the programmer would be forced to specify which conversion is meant. (A second example of this phenomenon was just seen in Ada in the previous section.)

A middle ground between the two extremes of eliminating all implicit conversions and allowing conversions that could potentially be errors is to allow only those implicit conversions that are guaranteed not to corrupt data. For example, Java follows this principle and only permits widening implicit conversions for arithmetic types. C++, too, adopts a more cautious approach than C toward narrowing conversions, generating warning messages in all cases except the int to char truncating implicit conversion.16

Even explicit casts need to be restricted in various ways by languages. Often, casts are restricted to simple types, or even just to the arithmetic types. If casts are permitted for structured types, then clearly a restriction must be that the types have identical sizes in memory. The translation then merely reinterprets the memory as a different type, without changing the bit representation of the data. This is particularly true for pointers, which are generally simply reinterpreted as pointing to a value of a different type. This kind of explicit conversion also allows for certain functions, such as memory allocators and deallocators, to be defined using a “generic pointer.” For example, in C the malloc and free functions are declared using the generic or “anonymous pointer” type void*:

```
void* malloc (size_t );
void free (void*);
```

and casts may be used to convert from any pointer type17 to void* and back again:

```
int* x = (int*) malloc(sizeof(int));
...
free( (void*)x );
```

Actually, C allows both of these conversions to be implicit, while C++ allows implicit conversions from pointers to void*, but not vice versa.

Object-oriented languages also have certain special conversion requirements, since inheritance can be interpreted as a subtyping mechanism, and conversions from subtypes to supertypes and back are necessary in some cases. This kind of conversion was discussed in more detail in Chapter 5. However, we mention here that C++, because of its mixture of object-oriented and nonobject-oriented features, as well as its compatibility with C, identifies four different kinds of casts, and has invented new syntax for each of these casts: static_cast, dynamic_cast, reinterpret_cast, and const_cast. The first, static_cast, corresponds to the casts we have been describing here18 (static, since the compiler interprets the cast, generates code if necessary, and the runtime system is not involved). Thus, the previous explicit cast example would be written using the C++ standard as follows:

```
x = static_cast<int>(2.3 + static_cast<double>(x / 2));
```

An alternative to casts is to allow predefined or library functions to perform conversions. For example, in Ada casts between integers and characters are not permitted. Instead, two predefined functions (called attribute functions of the character data type) allow conversions between characters and their associated ASCII values:

```
character'pos('a') -- returns 97, the ASCII value of 'a'
character'val(97) -- returns the character 'a'
```

16Stroustrup [1994], pp. 41–43, discusses why warnings are not generated in this case.
17“Not pointers to functions,” however.
18The reinterpret_cast is not needed for void* conversions, but for more dangerous conversions such as char* to int* or int to char*.

Conversions between strings and numbers are also often handled by special conversion functions. For example, in the Java class Integer in the java.lang library contains the conversion functions toString, which converts an int to a String, and parseInt, which converts a String to an int:

```
String s = Integer.toString(12345); // s becomes "12345"
int i = Integer.parseInt("54321"); // i becomes 54321
```

A final mechanism for converting values from one type to another is provided by a loophole in the strong typing of some languages. Undisciplined unions can hold values of different types, and without a discriminator or tag (or without runtime checking of such tags) a translator cannot distinguish values of one type from another, thus permitting indiscriminate reinterpretation of values. For example, the C++ declaration

```
union{
   char c;
   bool b;
} x;
```

and the statements

```
x.b = true;
cout << static_cast<int>(x.c) << endl;
```

would allow us to see the internal value used to represent the Boolean value true (in fact, the C++ standard says this should always be 1).

### 8.8 Polymorphic Type Checking

Most statically typed languages require that explicit type information be given for all names in each declaration, with certain exceptions about implicitly typed literals, constants, and variables noted previously. However, it is also possible to use an extension of type inference to determine the types of names in a declaration without explicitly giving those types. Indeed, a translator can either: (1) collect information on uses of a name, and infer from the set of all uses a probable type that is the most general type for which all uses are correct, or (2) declare a type error because some of the uses are incompatible with others. In this section, we will give an overview of this kind of type inference and type checking, which is called Hindley-Milner type checking for its convenors (Hindley [1969], Milner [1978]). Hindley-Milner type checking is a major feature of the strongly typed functional languages ML and Haskell.

First, consider how a conventional type checker works. For purposes of discussion, consider the expression (in C syntax) a[i] + i. For a normal type checker to work, both a and i must be declared, a as an array of integers, and i as an integer, and then the result of the expression is an integer.

Syntax trees show this in more detail. The type checker starts out with a tree such as the one shown in Figure 8.8.

![](img/85124354cf8e5cf8b578cdba2a298d9b_373_0.png)

Figure 8.8 Syntax tree for a[i] + i

First, the types of the names (the leaf nodes) are filled in from the declarations, as shown in Figure 8.9.

![](img/85124354cf8e5cf8b578cdba2a298d9b_373_1.png)

Figure 8.9 Types of the names filled in from the declarations

The type checker then checks the subscript node (labeled []); the left operand must be an array, and the right operand must be an int; indeed, they are, so the operation type checks correctly. Then the inferred type of the subscript node is the component type of the array, which is int, so this type is added to the tree, as shown in Figure 8.10.

![](img/85124354cf8e5cf8b578cdba2a298d9b_373_2.png)

Figure 8.10 Inferring the type of the subscript node

Finally, the + node is type checked; the two operands must have the same type (we assume no implicit conversions here), and this type must have a + operation. Indeed, they are both int, so the + operation is type correct. Thus, the result is the type of the operands, which is int, as shown in Figure 8.11.

![](img/85124354cf8e5cf8b578cdba2a298d9b_374_0.png)

Could the type checker have come to any other conclusion about the types of the five nodes in this tree? No, not even if the declarations of a and i were missing. Here's how it would do it. First the type checker would assign type variables to all the names for which it did not already have types. Thus, if a and i do not yet have types, we need to assign some type variable names to them. Since these are internal names that should not be confused with program identifiers, let us use a typical convention and assign the Greek letters α and β as the type variables for a and i. See Figure 8.12.

![](img/85124354cf8e5cf8b578cdba2a298d9b_374_1.png)

Note in particular that both occurrences of i have the same type variable β. Now the type checker visits the subscript node, and infers that, for this to be correct, the type of a must actually be an array (in fact, array of γ, where γ is another type variable, since we don't yet have any information about the component type of a). Also, the type checker infers that the type of i must be int (we assume that the language only allows int subscripts in this example). Thus, β is replaced by int in the entire tree, and the situation looks like Figure 8.13.

![](img/85124354cf8e5cf8b578cdba2a298d9b_374_2.png)
