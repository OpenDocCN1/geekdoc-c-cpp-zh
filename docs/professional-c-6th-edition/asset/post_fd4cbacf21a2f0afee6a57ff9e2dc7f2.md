
```
ranges::generate(values, nextNumber);
println("Vector contains {:n}", values);
print("Four more next numbers: ");
for (unsigned i { 0 }; i < 4; ++i) { print("{} ", nextNumber()); }
```

The output is as follows:

Vector contains 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Four more next numbers: 1, 2, 3, 4,

As the output demonstrates, generate() makes a copy of the lambda expression. This can be avoided using std::ref(), as explained earlier in this chapter, to pass a reference to the lambda expression instead of making a copy:

```
ranges::generate(values, std::ref(nextNumber));
```

The output now is:

Vector contains 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Four more next numbers: 11, 12, 13, 14,

## Constrained for_each

The following example demonstrates using the std::ranges::for_each() algorithm on a filtered view created with std::ranges::views::filter (defined in <ranges>). Only the even values from the vector are kept in the view. This filtered view is subsequently passed to for_each(), which multiplies the values by 10. Outputting the contents of the vector confirms that only the even values in the vector have been multiplied.

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
println("Before: {:n}", values);
ranges::for_each(values | views::filter([](int value) { return value % 2 == 0; }),
                 [](int& value) { value *= 10; });
println("After: {:n}", values);
```

The output is as follows:

Before: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
After: 1, 20, 3, 40, 5, 60, 7, 80, 9, 100

## Constrained-Only Algorithms

C++23 introduces new algorithms that are available only as constrained algorithms. They are all defined in the std::ranges namespace. These include the non-modifying sequence algorithms contains(), contains_subrange(), starts_with(), ends_with(), find_last(), find_last_if(), and find_last_if_not(), and the fold algorithms fold_left(), fold_left_first(), fold_right(), fold_right_last(), fold_left_with_iter(), and fold_left_first_with_iter().

Here is an example of some of the non-modifying sequence algorithms:

```
vector values { 11, 22, 33, 44, 55 };
vector v { 11, 22 };
println("{} contains {} = {}", values, ranges::contains(values, 33));
println("{} contains {} = {}", values, v, ranges::contains_subrange(values, v));
println("{} starts with {} = {}", values, v, ranges::starts_with(values, v));
```

This produces the following output:

```
[11, 22, 33, 44, 55] contains 33 = true
[11, 22, 33, 44, 55] contains [11, 22] = true
[11, 22, 33, 44, 55] starts with [11, 22] = true
```

The following is an example of two of the folding algorithms. `fold_left()` and `fold_right()` accept an initial value as one of their arguments, while `fold_left_first()` uses the first element in a given range as the starting value, and `fold_right_last()` uses the last element in a given range as the starting value. The example demonstrates the difference between a left and a right fold. The `fold_left_first()` and `fold_right_last()` algorithms return an optional, so `value_or()` is used to handle an empty result.

```
vector values { 500.0, 10.0, 2.0 };
auto foldedLeft { ranges::fold_left_first(values, divides<>{}) };
auto foldedRight { ranges::fold_right_last(values, divides<>{}) };
println("foldedLeft = {}", foldedLeft.value_or(0.0));
println("foldedRight = {}", foldedRight.value_or(0.0));
```

The output is:

```
foldedLeft = 25
foldedRight = 100
```

The left fold operation calculates ((500.0 / 10.0) / 2.0), while the right fold operation calculates (500.0 / (10.0 / 2.0)).

See your favorite Standard Library reference for more details on all these constrained algorithms.

## SUMMARY

This chapter provided coding examples for a selection of Standard Library algorithms. It also showed you that combining these algorithms with lambda expressions allows you to write elegant and easy-to-understand code. Together with the previous chapters, I hope you gained an appreciation for the usefulness and the power of the Standard Library containers and algorithms.

The following chapters continue the discussion of other C++ Standard Library functionality. Chapter 21 discusses regular expressions. Chapter 22 explains the date and time support. Chapter 23 shows how to generate random numbers. Chapter 24 covers a number of additional vocabulary types that are available for you to use. Finally, Chapter 25 gives a taste of some more advanced features, such as allocators and how to write your own Standard Library–compliant algorithms and containers.

## EXERCISES

By solving the following exercises, you can practice the material discussed in this chapter. Solutions to all exercises are available with the code download on the book’s website at www.wiley.com/go/proc++-6e. However, if you are stuck on an exercise, first reread parts of this chapter to try to find an answer yourself before looking at the solution from the website.

Exercise 20-1: Use your favorite Standard Library Reference to look up the parameters for the `ranges::fill()` algorithm. Ask the user for a number, and then use `fill()` to fill a `vector` of 10 integers with the given number. Write the contents of the `vector` to the standard output for verification. Provide a second solution using the `std::fill()` algorithm.

Exercise 20-2: Look back at the “Permutation Algorithms” section in Chapter 16, and then use a Standard Library Reference to figure out their parameters. Write a program that asks the user to enter a few numbers, and then use one of the permutation algorithms to print out all possible permutations of those numbers. Provide two solutions, one using only constrained algorithms and a second using legacy, unconstrained algorithms.

Exercise 20-3: Write a function called `trim()` that removes all whitespace at the beginning and end of a given string and returns the result. Use only constrained algorithms. Tip: to check if a character `c` is a whitespace character, you can use `std::isspace(c)`, defined in `<cctype>`. It returns a non-zero value if `c` is a whitespace character, 0 otherwise. Test your implementation with several strings in your `main()` function.

Exercise 20-4: Use a constrained algorithm to create a `vector` containing the numbers 1 to 20. Then, using a single constrained algorithm, copy all even and odd numbers to `evens` and `odds` containers without doing any space reservation on those containers, and, still with this single algorithm call, make sure the even numbers are in ascending sequence, while the odd numbers are in descending sequence. Carefully choose the type for the `evens` and `odds` containers. Hint: maybe there is something in Chapter 17 that you could use.

Exercise 20-5: The solution for Exercise 20-3 uses only constrained algorithms. Can you do the same using only legacy, unconstrained algorithms?

## 21

## String Localization and Regular Expressions

## WHAT'S IN THIS CHAPTER?

- How to localize your applications to reach a worldwide audience
- How to use regular expressions to do powerful pattern matching
- How to use regular expressions to validate strings, search sub-strings, find and replace strings, and more

## WILEY.COM DOWNLOADS FOR THIS CHAPTER

Please note that all the code examples for this chapter are available as part of this chapter’s code download on the book’s website at www.wiley.com/go/proc++-6e on the Download Code tab.

This chapter starts with a discussion of localization, which allows you to write software that can be localized to different regions around the world. An application that is properly localized displays numbers, dates, currencies, and so on in the appropriate format according to rules for a specific country or region.

The second part of this chapter introduces the regular expressions library, which makes it easy to perform pattern matching on strings. It allows you to search for substrings matching a given pattern, but also to validate, parse, and transform strings. Regular expressions are powerful. I recommend that you use them, as they are less error prone than manually writing your own string processing code.
