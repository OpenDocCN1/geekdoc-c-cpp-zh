The explicit null-ing of other.payload prevents other's destructor from freeing the transferred state.

In some cases, the programmer may know that a value will never be used after passing it as a parameter, but the compiler may be unable to deduce this fact. To force the use of a move constructor, the programmer can wrap the value in a call to the standard library move routine:

```
obj o4 = std::move(o3);
```

The move routine generates no code: it is, in effect, a cast. Behavior is undefined if the program actually does contain a subsequent use of o3.

Like regular references, r-value references can be used in the declaration of arbitrary variables in C++. In practice, they seldom appear outside the parameters of move constructors and the analogous move assignment methods, which overload the = operator.

# Closures as Parameters

A closure (as reference to a subroutine, together with its referencing environment) may be passed as a parameter for any of several reasons. The most obvious of these arises when the parameter is declared to be a subroutine (sometimes called a formal subroutine). In Ada one might write

```
1. type int_func is access function (n : integer) return integer;
2. type int_array is array (positive range <>) of integer;
3. procedure apply_to_A (f : int_func; A : in out int_array) is
4. begin
5.     for i in A'range loop
6.         A(i) := f(A(i));
7.     end loop;
8.     apply_to_A;
9. ..
   k : integer := 3;    -- in nested scope
   ..
10. function add_k (m : integer) return integer is
11. begin
12.     return m + k;
13. end add_k;
14. ..
   apply_to_A (add_k'Access, B);
```

As discussed in Section 3.6.1, a closure needs to include both a code address and a referencing environment because, in a language with nested subroutines, we need to make sure that the environment available to f at line 6 is the same that would have been available to add_k if it had been called directly at line 14—in particular that it includes the binding for k.

Subroutines are routinely passed as parameters (and returned as results) in functional languages. A list-based version of apply_to_a would look something like this in Scheme (for the meanings of car, cdr, and cons, see Section 8.6):