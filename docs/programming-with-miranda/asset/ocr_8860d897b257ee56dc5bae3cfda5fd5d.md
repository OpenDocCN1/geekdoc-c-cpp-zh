# Polymorphic type synonyms

It is also legal to have type synonyms that are entirely or partially comprised of polytypes. If a polytype appears on the right-hand side of a declaration then it must also appear on the left-hand side, between the == token and the new type name. For example, sametype_triple can be declared to be a triple of any type such as numbers or characters by defining it as a polytype:

```
sametype_triple * == (*,*,*)
```

An alternative and more general type synonym would be:

```
triple * *** *** == (***,**,*)
```

This is more general than the first version because it does not require all the elements of the three-tuple to have the same type.

Polymorphic type synonyms can be used to declare the types of functions in much the same way as other type synonyms. The only constraint is that it is necessary to indicate whether the type of the function is intended to be polymorphic or have a specific monomorphic type:

```
revNumTriple :: (sametype_triple num)
-> (sametype_triple num)
revNumTriple (x,y,z) = (z,y,x)
```

or

```
revAnyTriple :: triple * *** *** -> triple *** *** *
revAnyTriple (x,y,z) = (z,y,x)
```

# 2.7 Simple recursive functions

Miranda, like other functional programming languages, uses recursion as its main iteration control structure; this general mechanism can achieve the same effect as the imperative language features such as “while”, “repeat” and “for” loops.7 A recursive function definition is one where the name of the function being defined appears inside the function body. When the function is applied to an argument, an appearance of the function name in the function body causes a new copy of the function to be generated and then applied to a new argument. If the function name appears as part of an expression then the evaluation of the expression is suspended until the recursive function application returns a value.

Recursion is a very powerful and general mechanism which must be used carefully. At its simplest, it can be used to generate an infinite number of applications of the same function, for example:

7 See also Chapter 4.