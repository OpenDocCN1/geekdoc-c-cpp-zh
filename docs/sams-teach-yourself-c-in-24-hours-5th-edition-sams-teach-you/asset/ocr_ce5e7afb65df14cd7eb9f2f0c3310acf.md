Templates, a relatively new addition to C++, offer a solution to this problem. In addition, unlike old-fashioned macros, templates are an integrated part of the language and are type-safe and very flexible.

Templates enable you to create a general class and pass types as parameters to the template to build specific instances of the parameterized type.

# Instances of the Template

Templates enable you to teach the compiler how to make a list of any type of thing, instead of creating a set of type-specific lists. A PartsList is a list of parts; a CatList is a list of cats. The only way in which they differ is the type of the thing on the list. With templates, the type of the thing on the list becomes a parameter to the definition of the class.

The act of creating an object (from a class) or a specific type from a template is called instantiation, and the individual classes are called instances of the template.

# Template Definition

You declare a parameterized List object (a template for a list) with the template keyword, as in this code:

```
template <class T> // declare the template and the parameter
class List
{
public:
    List();
    // full class declaration here
};
```

The keyword template is used at the beginning of every declaration and definition of a template class. The template's parameters follow the keyword template; they are the items that will change with each instance. For example, in the list template shown in this code snippet, the type of the objects stored in the list will change. One instance might store a list of Integer objects, another a list of Animals.

In this example, the keyword class is used, followed by the identifier T. The keyword class indicates that this parameter is a type. The identifier T is used throughout the rest of the template definition to refer to the parameterized type. One instance of this class will substitute int everywhere T appears, and another will substitute Cat.