# Composite **

When implementing an ENCAPSULATED IMPLEMENTATION (313), or when realizing an INTERPRETER (442) configuration ...

...we sometimes need to treat atomic elements and aggregate elements of a whole-part hierarchy uniformly.

♦♦♦

Sometimes whole-part hierarchies are recursively composed of objects that all support the same interface. However, clients are often uninterested in either the concrete arrangement or the recursive nature of the structure—instead they want to use, and act on, the whole-part hierarchy as if it were a single entity.

Nevertheless, within the whole-part arrangement the hierarchical structure must often be preserved. For example, it may represent a corresponding hierarchy in an application domain, such as a network or warehouse topology, or a hierarchical file system. To complicate matters, the transparency of the hierarchy to clients should not break if its constituent objects are rearranged, for example when moving a directory or file in a file system structure to another directory or volume. In addition, an extension of the hierarchy with new object types that implement the common interface should have minimal effect on other types in the hierarchy. For example, the hierarchy should remain stable when extending a file system structure with a recycle bin or a new file type.

Therefore:

Declare a component interface that specifies the functionality common to all objects in the whole-part hierarchy, and subclass from this interface to realize the hierarchy’s specific objects and their recursive composition.

![](bbox=[0.165, 0.74, 0.88, 0.88])