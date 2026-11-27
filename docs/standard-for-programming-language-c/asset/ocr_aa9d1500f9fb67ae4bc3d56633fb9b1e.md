```
pair& operator=(const pair& p);
15	Effects: Assigns p.first to first and p.second to second.
16	Remarks: This operator shall be defined as deleted unless is_copy_assignable_v<first_type> is
true and is_copy_assignable_v<second_type> is true.
17	Returns: *this.
template<class U1, class U2> pair& operator=(const pair<U1, U2>& p);
18	Effects: Assigns p.first to first and p.second to second.
19	Remarks: This operator shall not participate in overload resolution unless is_assignable_v<first_
type&, const U1&> is true and is_assignable_v<second_type&, const U2&> is true.
20	Returns: *this.
pair& operator=(pair&& p) noexcept(see below);
21	Effects: Assigns to first with std::forward<first_type>(p.first) and to second with
std::forward<second_type>(p.second).
22	Remarks: This operator shall be defined as deleted unless is_move_assignable_v<first_type> is
true and is_move_assignable_v<second_type> is true.
23	Remarks: The expression inside noexcept is equivalent to:
is_nothrow_move_assignable_v<T1> && is_nothrow_move_assignable_v<T2>
24	Returns: *this.
template<class U1, class U2> pair& operator=(pair<U1, U2>&& p);
25	Effects: Assigns to first with std::forward<U>(p.first) and to second with
std::forward<V>(p.second).
26	Remarks: This operator shall not participate in overload resolution unless is_assignable_v<first_
type&, U1&&> is true and is_assignable_v<second_type&, U2&&> is true.
27	Returns: *this.
void swap(pair& p) noexcept(see below);
28	Requires: first shall be swappable with (17.5.3.2) p.first and second shall be swappable with
p.second.
29	Effects: Swaps first with p.first and second with p.second.
30	Remarks: The expression inside noexcept is equivalent to:
is_nothrow_swappable_v<first_type> && is_nothrow_swappable_v<second_type>
```

# 20.4.3 Specialized algorithms [pairs.spec]

```
template<class T1, class T2>
constexpr bool operator==(const pair<T1, T2>& x, const pair<T1, T2>& y);
1	Returns: x.first == y.first && x.second == y.second.
template<class T1, class T2>
constexpr bool operator!=(const pair<T1, T2>& x, const pair<T1, T2>& y);
2	Returns: x.first != y.first || (!(y.first < x.first) && x.second < y.second).
template<class T1, class T2>
constexpr bool operator<(const pair<T1, T2>& x, const pair<T1, T2>& y);
```