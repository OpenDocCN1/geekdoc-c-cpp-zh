templates and many types as arguments. The ideal is a kind of “plug compatibility” as we know it from the physical world, with a small number of standard plug designs.

# 24.3.1 Discovering a Concept

As an example, consider the String class template from §23.2:

```
template<typename C>

class String {

// ...

};
```

What is required of a type, X, for it to be used as an argument to String: String<X> ? More generally,

# Section 24.3.1

# Discovering a Concept

what does it take to be a character in such a character string class? An experienced designer will have a small number of likely answers to that question and start the design based on those. However, let us consider how we might answer it from first principles. We proceed through three stages of analysis:

[1]

First, we look at our (initial) implementation and determine which properties (operations, functions, member types, etc.) it uses from its parameter types (and the meaning of those operations). The resulting list is the minimal requirements for that particular template implementation.