# Chapter 30

```
void f2(initializer_list<int> Lst)
{
for (auto x : Lst)
cout << x << '\n';
}
```

# 30.3.2 Range-for Support

A range-for statement is mapped to a for-statement using an iterator as described in §9.5.1.

In <iterator>, the standard library provides std::begin() and std::end() functions for built-in arrays and for every type that provides member begin() and end(); see §33.3.

All standard-library containers (e.g., vector and unordered_map) and strings support iteration using range-for; container adapters (such as stack and priority_queue) do not. The container headers, such as <vector>, include<initializer_list>, so the user rarely has to do so directly.

# 30.4 Error Handling

The standard library consists of components developed over a period of almost 40 years. Thus, their style and approaches to error handling are not consistent:

+   •

C-style libraries consist of functions, many of which set errno to indicate that an error happened; see §13.1.2 and §40.3.