Thus, ambiguity is avoided in Ada by requiring type names in variable and function declarations in virtually all cases. Ada views simultaneous array variable declarations without type names as having separate, inequivalent types.

Note that one small special rule is made in Ada for aliases and subtypes. According to this rule, writing:

```
type Age is integer;
```

is illegal. The Ada compiler wants to know whether we want an actual new type or just an alias that should be considered equivalent to the old type. Here we must write either:

```
type Age is new integer;
-- Age is a completely new type
```

or:

```
subtype Age is integer;
-- Age is just an alias for integer
```

As noted previously, the subtype designation is also used to create subset types, which are also not new types, but indications for runtime value checking.

C uses a form of type equivalence that falls between name and structural equivalence, and which can be loosely described as “name equivalence for structs and unions, structural equivalence for everything else.” What is really meant here is that applying the struct or union type constructor creates a new, nonequivalent, type. Applying any other type constructor, or using a typedef, does not create a new type but one that is equivalent to every other type with the same structure (taking into account the special rule for structs and unions).

# Example

```
struct A{
    char x;
    int y;
};
struct B{
    char x;
    int y;
};
typedef struct A C;
typedef * P;
typedef struct B * Q;
typedef struct A * R;
typedef int S[10];
```