Note that multi-line comments nest, meaning that the multi-line comment will only be terminated when the number of end-comment pairs match the number of begin-comment pairs preceding it.

+   Single-line comments using the `//` delimiter, which signals a comment until the next end-of-line, such as

```
// This is a single-line comment
```

+   Documentation comments using the `///` delimiter, which signals a special form of comment (similar to the C# comment of the same form) that can be used to extract documentation for the element that follows.

Of the three, the multi-line comment form isn't seen much in general F# usage, and for the most part is present solely to support F# cross-compiling OCaml code.

The documentation comment supports much, if not all, of the same kinds of XML documentation “hints” that the C# documentation syntax supports, such as:

```
/// <summary>This is a cool function</summary>
/// <remarks>Use it wisely...</remarks>
```

Note that if developers stick primarily to the single-line and documentation comment forms for regular use, swatches of code can be temporarily removed from use via the multi-line comment form, which can be particularly useful given the nesting nature of multi-line comments.

# IDENTIFIERS

Identifiers in F# generally follow the same rules as C# or C++, in that any combination of Unicode characters defined as letters (uppercase or lowercase), digits, and the underscore are allowed, provided that the first character is a letter. For the C# developer, this is identical to how C# operates.

Like most languages, F# reserves certain character combinations for its own use, typically as keywords in the language. F# defines the following as unacceptable identifiers, either because they are keywords, or because the F# team wants to reserve them for future use (meaning they might become keywords in a future release of the F# language):

```
abstract and as assert atomic base begin break checked class component const constraint constructor continue default delegate do done downcast downto eager elif else end event exception extern external false finally fixed for fun function functor global if in include inherit inline interface internal land lazy let lor lsl lsr lxor match member method mixin mod module mutable namespace new null new object of open or override parallel private process protected public pure rec return sealed sig static struct tailcall then to trait true try type upcast use val virtual void volatile when while with yield
```

Not all these identifiers are currently used, and some may end up never being used, depending on future directions the language takes. Even should the language later permit using them, none of the preceding words should ever be used as an identifier, for developer sanity if nothing else.