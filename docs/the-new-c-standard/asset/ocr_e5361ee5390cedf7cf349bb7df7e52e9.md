![](bbox=[0.33, 0.05, 0.73, 0.22])

**Figure 297.1:** Number of structure and union type definitions containing a given number of members (members in any nested definitions are not included in the count of members of the outer definition). Based on the visible form of the `.c` and `.h` files.

*Enumeration constants in a single enumeration [4096]*

# Common Implementations

The only known implementation restrictions on enumeration constants in an enumeration is the amount of available memory.

# Coding Guidelines

Enumerators are unstructured in the sense that it is not possible to break down an enumerator into component parts to be included in some higher-level enumerator:

+   - Would an application ever demand a large number of enumeration constants in a single enumerator? There are some cases where a large number do occur; for instance, specifying the tokens in the SQL/2 grammar requires 318 enumeration constants. Limiting the number of enumeration constants in an enumeration would not appear to offer any benefits, especially since there is no mechanism (like there is for structure members) for creating hierarchies of enumeration constants.

63 levels of nested structure or union definitions in a single struct-declaration-list **299**

# Commentary

The specification of definitions, rather than types, suggests that this limit does not include nested structures and unions that occur via the use of typedef names.

![](bbox=[0.32, 0.7, 0.71, 0.9])

**Figure 298.1:** Number of enumeration types containing a given number of enumeration constants. Based on the visible form of the `.c` and `.h` files (also see Figure 1439.1).