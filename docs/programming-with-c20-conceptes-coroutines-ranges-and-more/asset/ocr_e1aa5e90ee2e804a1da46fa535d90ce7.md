```
struct A {
    bool operator==(B&) const { return true; } ①
};

struct B {
    bool operator==(const A&&) const { return false; } ②
};
```

The piece of code in Listing 6.18 is questionable. Not because of the silly return true and false. Have a look at the parameter signatures. ① takes a non-const parameter, which is quite questionable. On the other hand, ② looks like a signature as it ought to be. Despite the missing const on ④, this code works just fine, as long as it is not invoked with a const object of type B. What are the odds for that? Well, if there is a const B object, the code stops compiling. Assume that it compiled in C++-17, it implies that it worked correctly in C++-17, missing const or not. Remember that in C++-20 we have consistent comparisons? They are consistent even without the spaceship operator. Why? Because for the equality operator, it allows the compiler to reverse the arguments. When it does this with the code in Listing 6.18, ④ becomes the better match in the overload set, because it does not have the const. Using ⑤ requires an internal const-cast of the compiler for object A. These additional actions make ③ the better match, as there is none required. Now, the code was worked in C++-17, but for the wrong reasons. There are more corner-case examples like this. All of them reveal inconsistencies. By upgrading your code to C++-20, the compiler will point all these inconsistencies out to you. The assumption is that such things happen only very, very rarely.

# Cliff notes

+   - Consistent comparisons are a valuable feature that can take a lot of boiler-plate code from our plate. At the same time it ensures that our comparisons are heterogeneous and with that consistent.
+   - The compiler may reverse every comparison of the form `a.operator==(b)`: the compiler may change it to `b.operator==(a)`, if this is the best match.
+   - For that reason you no longer need the friend-trick, just declare your comparison operators as member functions.