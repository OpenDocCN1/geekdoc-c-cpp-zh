Finally, suppose we have a language in which many types support a to_string operation that will generate a character-string representation of an object of that type. We might then be able to write a polymorphic print routine that accepts an argument of any type for which to_string is defined. The to_string operation might itself be polymorphic, built in, or simply overloaded; in any of these cases, print could call it and output the result.

In short, overloading allows the programmer to give the same name to multiple objects, and to disambiguate (resolve) them based on context—for subroutines, on the number or types of arguments. Coercion allows the compiler to perform an automatic type conversion to make an argument conform to the expected type of some existing routine. Polymorphism allows a single routine to accept arguments of multiple types, provided that it attempts to use them only in ways that their types support.

# CHECK YOUR UNDERSTANDING

+   21. Explain the importance of information hiding.
+   22. What is an opaque export?
+   23. Why might it be useful to distinguish between the header and the body of a module?
+   24. What does it mean for a scope to be closed?
+   25. Explain the distinction between “modules as managers” and “modules as types.”
+   26. How do classes differ from modules?
+   27. Why might it be useful to have modules and classes in the same language?
+   28. Why does the use of dynamic scoping imply the need for run-time type checking?
+   29. Explain the purpose of a compiler’s symbol table.
+   30. What are aliases? Why are they considered a problem in language design and implementation?
+   31. Explain the value of the restrict qualifier in C.
+   32. What is overloading? How does it differ from coercion and polymorphism?
+   33. What are type classes in Haskell? What purpose do they serve?