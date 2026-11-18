# Table 66 — compare() results

| Condition | Return Value |
|---|---|
| size() < str.size() | < 0 |
| size() == str.size() | == 0 |
| size() > str.size() | > 0 |

```
constexpr int compare(const charT* s) const;

17 Effects: Equivalent to: return compare(basic_string_view(s));

constexpr int compare(size_type pos1, size_type n1, const charT* s) const;

18 Effects: Equivalent to: return substr(pos1, n1).compare(basic_string_view(s));

constexpr int compare(size_type pos1, size_type n1, const charT* s, size_type n2) const;

19 Effects: Equivalent to: return substr(pos1, n1).compare(basic_string_view(s, n2));
```

# 24.4.2.7 Searching

```
[string.view.find]
```

+   1 This section specifies the basic_string_view member functions named find, rfind, find_first_of, find_last_of, find_first_not_of, and find_last_not_of.

+   2 Member functions in this section have complexity O(size() * str.size()) at worst, although implementations should do better.

+   3 Each member function of the form
+   
+   constexpr return-type F(const charT* s, size_type pos);
+   
+   is equivalent to return F(basic_string_view(s), pos);

+   4 Each member function of the form
+   
+   constexpr return-type F(const charT* s, size_type pos, size_type n);
+   
+   is equivalent to return F(basic_string_view(s, n), pos);

+   5 Each member function of the form
+   
+   constexpr return-type F(charT c, size_type pos);
+   
+   is equivalent to return F(basic_string_view(&c, 1), pos);
+   
+   constexpr size_type find(basic_string_view str, size_type pos = 0) const noexcept;

+   6 Let xpos be the lowest position, if possible, such that the following conditions hold:
+   
+   (6.1) — pos <= xpos
+   
+   (6.2) — xpos + str.size() <= size()
+   
+   (6.3) — traits::eq(at(xpos + I), str.at(I)) for all elements I of the string referenced by str.

+   7 Effects: Determines xpos.

+   8 Returns: xpos if the function can determine such a value for xpos. Otherwise, returns npos.

+   9 constexpr size_type rfind(basic_string_view str, size_type pos = npos) const noexcept;
+   
+   Let xpos be the highest position, if possible, such that the following conditions hold:
+   
+   (9.1) — xpos <= pos
+   
+   (9.2) — xpos + str.size() <= size()