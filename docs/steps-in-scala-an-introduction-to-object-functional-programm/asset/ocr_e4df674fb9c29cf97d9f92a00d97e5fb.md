Scala can easily be used as a scripting language since Scala's distribution includes a compiler as well as an interpreter.

In Scala one can define classes or traits, that is, classes that cannot be instantiated but only inherited, that can be composed via mixins. Scala does not include the following _useless_ Java features: static members, primitive types (everything is an object), break and continue commands, special treatment of interfaces, wildcards, raw types, and enums. On the other hand, Scala has a _lightweight syntax_: that is, a simplified form of its basic syntax that comes from a number of features: semicolon inference, type inference, lightweight classes, extensible APIs, and closures, that is, special functions, as control abstractions. As a result, Scala programs tend to be shorter than their Java counterparts.

The actor model is a sort of object-oriented abstraction of concurrency [3]. An actor is an agent that has a mail address and, consequently, a mailbox and a behavior. Actors communicate by message passing and carry out their actions concurrently. Erlang was the first widely used programming language that provided an actor library. Scala also provides an actor library. However, the library has been implemented in such a way that users think it is part of the original syntax of the language. This is the best example of Scala's ability to grow as a language.

XML content can be used directly in Scala programs. For example, one can assign an XML tree to a variable as follows:

```
var person =
<person>
  <name>
    <first_name>Alan</first_name>
    <last_name>Turing</last_name>
  </name>
  <profession>Computer Scientist</profession>
  <profession>Mathematician</profession>
  <profession>Cryptographer</profession>
</person>
```

These and a number of other features have made Scala a popular programming language that is currently used by many enterprises. Our sincere hope is that this brief overview of the key features of Scala has whetted your appetite for more Scala!