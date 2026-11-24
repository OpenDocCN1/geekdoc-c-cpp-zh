```
1 std::vector<int> v{2, 3, 4, 5, 6}; ①
2
3 size_t idx{0}; ② Belongs to the for but is in outer scope
4 for(const auto& e : v) {
5     ③ Show the position using idx
6     printf("[%zd] %d\n", idx++, e);
7 }
```

We declare a std::vector<int> v, in ①, and fill it with some numbers. Then we declare, in ②, the variable idx and initialize it with zero. Please note that idx is declared outside of the range-based for-loop that directly follows the declaration of idx. In this range-based for-loop, we iterate over the entire vector v, printing its value and its position. The position is where we need idx. As you can see in ③, idx is also post-incremented to reflect the iteration step.

Now, this code is kind of okay. One issue is that idx belongs to the range-based for-loop, but this relationship is not evident. Imagine this code snippet being part of a large code base. Chances are high that, over time, idx will cease being used directly before the range-based for-loop. Then, the relationship would be more obfuscated. Things would become even more problematic if some in-between code were to set idx to something other than zero.

A pragmatic solution we can apply here is to put both idx and the range-based for-loop in a scope, as you can see below in ④:

```
1 std::vector<int> v{2, 3, 4, 5, 6};
2
3 { ④ The scope ties idx and the loop together
4     size_t idx{0};
5     for(const auto& e : v) { printf("[%zd] %d\n", idx++, e); }
6 }
```

The additional scope makes the intent of the code clear. It should prevent us from getting into trouble should the two disconnect over time. Yet, we have to write the scope and, as usual, indent the statements in the scope one more level. Our code then becomes a bit harder to read because the natural flow is broken. Depending on the maximal line length and indentation rules, we can end up with more lines than we had before.