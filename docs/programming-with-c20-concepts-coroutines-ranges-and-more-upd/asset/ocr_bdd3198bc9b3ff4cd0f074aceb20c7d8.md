The vector, results, is then used in a range-based for-loop that prints out all the odd numbers.

Aside from a couple of algorithms, we need to know from the STL, this code creates two intermediate vectors. This makes two names, and we must develop good names. Additionally, these vectors do allocate memory. In real-world code, the odd-filter and the multiplication could be more distributed, making it hard to see the relationship.

While STL algorithms are a great thing, they are not composable, leading to code as in Listing 3.9 on page 112. In general, STL algorithms are hard to compose. Ranges address this, as we see in the following example, Listing 3.10.

```
1 std::vector<int> numbers{2, 3, 4, 5, 6};
2
3 auto results =
4 numbers | std::views::filter(is_odd) |
5 std::views::transform([](int n) { return n * 2; });
6
7 for(int n : results) { std::cout << n << ' '; }
8
9
```

We can see that A is unchanged. Now, numbers is also the only declared vector in code. After declaring numbers, we see in B the use of ranges. The syntax might be familiar. It looks like the pipe operation under Unix. First, numbers is piped into filter, which filters out the odd numbers. The result is then piped into transform, which does the multiplication. This code is so much better than the previous version. No intermediate vectors. No names that may distract others. The two operations, filter and transform, are there in a single statement. Thanks to the other motivation of ranges, fewer code duplications mentioned in §3.11 on page 107, the code is immediately very readable, even without deep knowledge about the STL.

To be able to use ranges, we need some terminology, presented below, which will help clarify issues and prevent misunderstandings in what follows.