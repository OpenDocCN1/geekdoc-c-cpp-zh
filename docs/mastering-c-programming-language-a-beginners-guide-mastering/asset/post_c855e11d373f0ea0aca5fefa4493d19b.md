
- Multiple attributes for a single piece of code: In C++, multiple attributes may now be applied to a single piece of code. In such an instance, the compiler evaluates each of the characteristics in the order in which they are written. This enables programmers to create code that can include many restrictions.

### Example

```
#include <iostream>
// Compilers do not yet support this
// feature, but it will be added in the future.
[[nodiscard]] int g(int h) [[expects:h > 0]]
{
    std::cout << " Always greater than 0"
            << " and return val "
            << "always utilized";
}
```

## DIFFERENCES BETWEEN C++ AND C# CHARACTERISTICS

There is a significant difference between C# and C++ attributes. Deriving from System in C# allows the programmer to specify additional characteristics. Unlike in C++, where the meta information is fixed by the compiler and cannot be used to define new user-defined characteristics, in C# the meta information is not fixed by the compiler and may be used to define new user-defined attributes. This limitation was put in place to prevent the language from developing into a new form that would have made it more difficult.

## ATTRIBUTES IN METADATA

The metadata characteristics describe the content's credentials. These qualifiers can be used to change how the material is processed.

The metadata attributes are commonly used to filter material based on their values. Another common application is to mark content based on its values, as for by highlighting the impacted words in the output. Filtering is often done using audience, platform, product, and otherprops, and flagging is done with the same characteristics plus rev. For example, designating stages in a job as optional or mandatory, status and significance are utilized for tool-specific or transform-specific behavior.

A metadata attribute, in general, offers a list of one or more qualification values separated by whitespace. The audience attribute administrator programmer, for example, classifies the material as being relevant to administrators and programmers.

The audience, platform, and product metadata for a subject can be represented using properties on the topic element or components in the topic prologue. While the metadata components are more descriptive, the values have the same meaning and can be used together.

- audience: When the values from the enumerated attributes of the audience metadata element are used in the audience attribute of a content element, they have the same meaning. The “user” value, for example, has the same meaning whether it appears in the type property of a topic's audience element or the audience attribute of a content element. The idea applies to the audience element's type, job, and experience level properties.

The audience attribute's values can also be used to point to a more detailed description of an audience in an audience element. When referring to the same audience in an audience attribute, use the name of the audience from the audience element. The audience property accepts a list of values separated by blanks that may or may not match the name value of any audience components.

- platform: The operating system, hardware, or other environment can all be considered platforms. This property is the subject metadata's counterpart of the platform element.

The platform property accepts a list of values separated by blanks, which may or may not correspond to the content of a platform element in the prologue.

- product: The name, version, brand, or internal code or number of the product or component. This property is the subject metadata's counterpart of the prodinfo element.

The product property accepts a list of values separated by blanks, which may or may not match the prodname element's value.

- importance: The importance of the material is measured in terms of its priority. This property accepts a single enumeration value.

- rev: The revision level's unique identifier.

- status: The current state of the content and this property accepts a single enumeration value.

## PROVIDING METADATA TO THE COMPILER WITH ATTRIBUTES

When it comes to features that enable reflection or introspection on types or data, as well as standard procedures for defining language extensions, C++ has been severely lacking. As a result, compilers have created their own extensions specifically for this purpose. The VC++ __declspec() specifier and the GCC __attribute__(...) specifier are two examples. C++11, on the other hand, adds the idea of attributes, which allow compilers to incorporate extensions or even embedded domain-specific languages in a standard fashion. The new C++ standards establish a number of characteristics that all compilers must support.

### How To Do It

Use standard attributes to provide hints for the compiler about various design goals:

- To guarantee that the return value from a function cannot be overlooked, declare the function with [[nodiscard]] attribute:

```
[[nodiscard]] int get_value()
{
    return 30;
}
get_value();
```

- Alternatively, we may use the [[nodiscard]] property to specify enumerations and classes as the return type of a function; in this case, the return result of any function yielding such a type cannot be ignored:

```
enum class [[nodiscard]] ReturnCodes {
    OK, NoData, Error };
ReturnCodes get_value4()
{
    return ReturnCode::OK;
}
```

```
struct [[nodiscard]] Item { };

Item get_value5()
{
    return Item { };
}
```

```
get_value4()
get_value5()
```

- Declare functions or types that are considered deprecated with the [[deprecated]] attribute to ensure that the compiler issues a warning when they are used:

```
[[deprecated("Use function2()")]]
void function()
{
}
```

```
class [[deprecated]] foo
{
};
```

- Use the [[maybe_unused]] attribute to prevent the compiler from emitting a warning for unused variables:

```
double run([[maybe_unused]] int f,
           double g)
{
    return 2 * g;
}
[[maybe_unused]] auto c = get_value();
```

- Use the [[fallthrough]] property to prevent the compiler from flagging the deliberate fall-through case labels in a switch statement with a warning:

```
void option2() { }
void option3() { }
int alternative = get_value();
switch (alternative)
{
case 2:
    option2();
    [[fallthrough]];
case 3:
    option3();
}
```

### How Does It Work?

The attributes are a very versatile element of C++; they may be used practically anywhere, but their real usage is determined for each attribute. Types, functions, variables, names, code blocks, and whole translation units can all benefit from them.

Attributes are given using double square brackets (for example, [[attr]]), and a declaration can have several attributes (for example, [[attr, attr2, attr3]]).

Attributes can have arguments, such as [[mode (greedy)]], and they can also be completely qualified, such as [[sys: hidden]] or [[using sys: visibility (hidden), debug]].

```
int b [[attr1]], c [[attr2]];
int [[attr1]] b, c;
int [[attr1]] b, [[attr2]], c;
```

Attributes cannot exist in a namespace declaration; however they can occur anywhere in a namespace as a single line declaration. In this example, whether an attribute applies to the next declaration, the namespace, or the translation unit is unique to each attribute:

```
namespace test [[debug]];
```

Attributes are frequently disregarded or very briefly addressed in current C++ programming books and tutorials, and this is likely due to the fact that developers cannot really use them.

Attributes are frequently overlooked or very briefly addressed in current C++ programming books and tutorials, and this is likely due to the fact that developers cannot create attributes because this language feature is meant for compiler implementations. It may be possible to define user-provided characteristics in some compilers; one such compiler is GCC, which offers plugins that bring more
