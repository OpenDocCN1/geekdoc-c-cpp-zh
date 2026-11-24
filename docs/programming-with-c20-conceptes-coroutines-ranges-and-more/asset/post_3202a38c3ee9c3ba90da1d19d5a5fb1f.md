
- 6. The type used in Args must support the + operation. This is a very subtle requirement that harshly yells at us once we violate it. It is also a design choice of the implementor of Add. Instead of operator+, one could also require that the type comes with a member function Addition. That would, of course, rule out built-in types. Should we miss that, we again get these page-long errors that are hard to see through. Only documentation helps at this point, and documentation over time may disagree with the implementation. In such a case, I prefer a check by the compiler over documentation.

- 7. The operation + should be noexcept, since Add itself is noexcept. Did you spot that initially? The implementation of Add in Listing 1.5 on page 21 and before was always marked noexcept. Why? Because it mainly adds numbers, and I don't want to have a try-catch-block around something like 3 + 4. But since Add is a generic function, it also works with, for example, a std::string, which can throw an exception. Writing a check for the noexceptness of operator+ pre C++17 is an interesting exercise.

- 8. The return type of operation + should match that of Args. Another interesting and often overlooked requirement. It is surprising should operator+ of type T return type U. Sometimes, there are good reasons for such a behavior, but it doesn't seem plausible in the case of Add. Let's restrict this as well.

To implement all these requirements above the standard provides us with a requires-expression. Figure 1.2 on page 25 shows how a requires-expression looks. I read it like a constructor of type requires. You can also see it as a function without a return type. After the name requires, which is always the same, we have the optional parameter list. Like in a regular function, this parameter list can be empty or can have entries. It is important to understand that a requires-expression is only used at compile-time to evaluate the different requirements it brings. It never enters our binary.

The parameters we can define in the parameter list of a requires-expression can consist of any type that is available, like int, char, std::string, or custom classes like MyClass. Because a requires-expression is always used in some kind of template context, we can also refer to template arguments, as Figure 1.2 on page 25 shows with T and U.

![](img/803936c2944ddb5f3b4ce388d7d44814_25_0.png)

Figure 1.2: Parts of a requires-expression.

We are totally free when it comes to the qualifiers of these types. We can say that a requires-expression takes a const T& or a const T*. Well, we can even start entering the east and west const debate. Shaping these parameters helps us later when we refer to them in the body of a requires-expression which we will see in §1.12.1 on page 40.

Next in a requires-expression is the body, like with a function. This body comes with a requirement itself. It must contain at least one requirement.

> **The difference between a requires-clause and a requires-expression**
>
> A requires-clause (3, C5) is a boolean expression. A requires-expression is more complicated. Much like we know it from noexcept. We can say that a function is noexcept, but we can also query whether a function is noexcept.
> We can see a requires-clause like an if that evaluates a boolean expression, and a requires-expression returns such a boolean value.

## 1.5 Requirement kinds in a requires-expression

The body of a requires-expression can use four different requirements:

- Simple requirement (SR)
- Nested requirement (NR)
- Compound requirement (CR)
- Type requirement (TR)

The parenthesized letter pairs are for reference in the following code examples.
We will explore the first three requirements using Add, and the requirements we established in §1.4 on page 23. The type requirement doesn't make sense for Add. It is explained without using Add.

### 1.5.1 The simple requirement

As the name implies, a simple requirement checks for a simple thing, namely whether a certain statement is valid. For the Add example, Listing 1.6 illustrates a simple requirement that checks whether the fold expression used in the body of Add is valid.

```
1 requires(Args... args)
2 {
3     (... + args); ① SR: args provides +
4 }
```

This check ensures that the type passed to Add provides operator+. We just have to check our first requirement ②.

### 1.5.2 The nested requirement

Having successfully checked our requirement ② brings us to the next requirement, the nested requirement. With this requirement kind, we can implement our requirements ④ and ⑤ as Listing 1.7 shows. A nested requirement can nest all the other requirement types. You can see it as a way to start a new requires-clause inside a requires-expression.

```
1 requires(Args... args)
2 {
3     (... + args); ① SR: args provides +
4     requires are_same_v<Args...>; ② NR: All types are the same
5     requires sizeof...(Args) > 1; ③ NR: Pack contains at least two
6     elements
7 }
```

A nested requirement evaluates the return value of an expression. In the case of ⑤, the nested requirement ensures that there are at least two elements in the parameter pack. The requires in front of each nested requirement is crucial. Without this requires, we look at a simple requirement. As great as a simple requirement is, at this point, it’s the wrong tool. A simple requirement would, in the case of ⑥, always return true regardless of the number of elements in the parameter pack. Only the requires in front makes it a nested requirement. This is a trap you should not fall into.

One important remark is that all parameters we define in the optional parameter list of the requires-expression should only appear as unevaluated operands. That means that these optional local parameters can be used in a sizeof or decltype expression. Still, we cannot pass them, for example, to a constexpr function, because even in this case, they would be evaluated.

### 1.5.3 The compound requirement

The two last requirements for the function Add can be checked with a compound requirement. We can check two things with a compound requirement, the return type of an expression and the noexceptness of that expression. Listing 1.8 shows the compound requirement for the requirements ⑦ and ⑧ of Add.

```
requires(Args... args)
{
    (... + args);
    requires are_same_v<Args...>;
    requires sizeof...(Args) > 1;
}
// CR: ...args is noexcept and the return type is the same as the first argument type
// { (... + args) } noexcept;
// { (... + args) } -> same_as<first_arg_t<Args...>>;
{ (... + args) } noexcept -> same_as<first_arg_t<Args...>>;
```

Probably no surprise, a compound requirement uses curly braces to form a scope or compound statement. Here we again see Add's fold expression. I dislike this repetition, but it comes mainly from the fact that the Add example is trivial. Next to the fold expression in the compound statement, we see noexcept. This tells the compiler to check whether the expression in the curly braces is noexcept. The compound requirement yields false should that be not true. With that, we have a very easy way to check the noexceptness of an expression.

| Code | Requires-expression kind | Description |
| :--- | :--- | :--- |
| `(... + args);` | Simple requirement | Asserts that the operation `a + b` is possible. |
| `requires are_same_v<Args...>;` | Nested requirement | Asserts that all types of the pack Args are of the same type. |
| `{ (... + args) } noexcept;` | Compound requirement | Asserts that the plus operation is noexcept. |
| `{ (... + args) } -> same_as<U>;` | Compound requirement | Asserts that the return type of the plus operation is the same as U. |
| `{ (... + args) } noexcept -> same_as<U>;` | Compound requirement | Combination of the two compound requirements. Asserts that the return type of the plus operation is the same as U and the operation is noexcept. |

After noexcept, we see a token sequence that looks like a trailing return type, and we can read it as such. This trailing return type-like arrow is followed by a concept. At this point, we must use a concept. Type-traits won't work at this place. The con-
