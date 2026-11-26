You were introduced to `constexpr` in Lesson 3, where you learned that `constexpr` offers a powerful way to improve the performance of a C++ application. By marking functions that operate on constants or `const` expressions as `constexpr`, you instruct the compiler to evaluate those functions and insert their result instead of inserting instructions that compute the result when the application is executed. This keyword can also be used with classes and objects that evaluate as constants, as demonstrated in Listing 9.18. Note that the compiler ignores `constexpr` when a function or class is used with entities that are not constant.

# Input

# Listing 9.18 Using `constexpr` with the `Human` Class

```
0: #include <iostream>
1: using namespace std;
2:
3: class Human
4: {
5:   int age;
6: public:
7:   constexpr Human(int humansAge):age(humansAge) {}
8:   constexpr int GetAge() const { return age; }
9: };
10:
11: int main()
12: {
13:   constexpr Human somePerson(15);
14:   const int hisAge = somePerson.GetAge();
15:
16:   Human anotherPerson(45); // not constant expression
17:
18:   return 0;
19: }
```

# Output

The code snippet produces no output.

# Analysis

Note the slight modification in the class `Human` in Lines 3 through 9. It now uses `constexpr` in the declaration of its constructor and the member function `GetAge()`. This little addition tells the compiler to evaluate the creation and usage of instances of the class `Human` as a constant expression, where possible. `somePerson` in Line 13 is declared as a constant instance and used as one in Line 14. Therefore, this instance is likely to be evaluated by the compiler, and the code will be optimized for performance at execution. The instance `anotherPerson` in Line 16 is not declared to be a constant, and therefore its instantiation or usage may not be treated by the compiler as a constant expression.