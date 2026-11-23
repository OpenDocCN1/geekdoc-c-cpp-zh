14. Suppose you wish to overload the operator <= so that it applies to the type Money defined in Display 11.5. What do you need to add to the description of Money given in Display 11.5?

15. Is it possible using operator overloading to change the behavior of + on integers? Why or why not?

# Rules on Overloading Operators

+   - When overloading an operator, at least one argument of the resulting overloaded operator must be of a class type.
+   - An overloaded operator can be, but does not have to be, a friend of a class; the operator function may be a member of the class or an ordinary (non-friend) function. (Overloading an operator as a class member is discussed in Appendix 8)
+   - You cannot create a new operator. All you can do is overload existing operators, such as +, -, *, /, %, and so forth.
+   - You cannot change the number of arguments that an operator takes. For example, you cannot change % from a binary to a unary operator when you overload %; you cannot change ++ from a unary to a binary operator when you overload it.
+   - You cannot change the precedence of an operator. An overloaded operator has the same precedence as the ordinary version of the operator. For example, x*y+y always means (x*y)+y, even if x, y, and z are objects and the operators + and * have been overloaded for the appropriate classes.
+   - The following operators cannot be overloaded: the dot operator (.), the scope resolution operator (::), and the operators .* and ?:, which are not discussed in this book.
+   - Although the assignment operator = can be overloaded so that the default meaning of = is replaced by a new meaning, this must be done in a different way from what is described here. Overloading = is discussed in the section “Overloading the Assignment Operator” later in this chapter. Some other operators, including [] and ->, also must be overloaded in a way that is different from what is described in this chapter. The operators [] and -> are discussed later in this book.

# Constructors for Automatic Type Conversion

If your class definition contains the appropriate constructors, the system will perform certain type conversions automatically. For example, if your program contains the definition of class Money given in Display 11.5, you could use the following in your program: