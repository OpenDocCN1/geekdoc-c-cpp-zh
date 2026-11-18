+   (1.1) — pos <= xpos and xpos < size();
+   (1.2) — traits::eq(at(xpos), sv.at(I)) for some element I of the data referenced by sv.
+   2 Returns: xpos if the function can determine such a value for xpos. Otherwise, returns npos.
+   `size_type find_first_of(const basic_string& str, size_type pos = 0) const noexcept;`
+   3 Effects: Equivalent to: return find_first_of(basic_string_view<charT>(str), pos);
+   `size_type find_first_of(const charT* s, size_type pos, size_type n) const;`
+   4 Returns: find_first_of(basic_string_view<charT, traits>(s, n), pos).
+   `size_type find_first_of(const charT* s, size_type pos = 0) const;`
+   5 Requires: s points to an array of at least traits::length(s) + 1 elements of charT.
+   6 Returns: find_first_of(basic_string_view<charT, traits>(s), pos).
+   `size_type find_first_of(charT c, size_type pos = 0) const;`
+   7 Returns: find_first_of(basic_string(1, c), pos).

# 24.3.2.7.5 basic_string::find_last_of [string.find.last.of]

+   `size_type find_last_of(const basic_string_view<charT, traits> sv, size_type pos = npos) const noexcept;`
+   1 Effects: Determines the highest position xpos, if possible, such that both of the following conditions hold:
+   (1.1) — xpos <= pos and xpos < size();
+   (1.2) — traits::eq(at(xpos), sv.at(I)) for some element I of the data referenced by sv.
+   2 Returns: xpos if the function can determine such a value for xpos. Otherwise, returns npos.
+   `size_type find_last_of(const basic_string& str, size_type pos = npos) const noexcept;`
+   3 Effects: Equivalent to: return find_last_of(basic_string_view<charT>(str), pos);
+   `size_type find_last_of(const charT* s, size_type pos, size_type n) const;`
+   4 Returns: find_last_of(basic_string_view<charT, traits>(s, n), pos).
+   `size_type find_last_of(const charT* s, size_type pos = npos) const;`
+   5 Requires: s points to an array of at least traits::length(s) + 1 elements of charT.
+   6 Returns: find_last_of(basic_string_view<charT, traits>(s), pos).
+   `size_type find_last_of(charT c, size_type pos = npos) const;`
+   7 Returns: find_last_of(basic_string(1, c), pos).

# 24.3.2.7.6 basic_string::find_first_not_of [string.find.first.not.of]

+   `size_type find_first_not_of(const basic_string_view<charT, traits> sv, size_type pos = 0) const noexcept;`
+   1 Effects: Determines the lowest position xpos, if possible, such that both of the following conditions hold:
+   (1.1) — pos <= xpos and xpos < size();
+   (1.2) — traits::eq(at(xpos), sv.at(I)) for no element I of the data referenced by sv.
+   2 Returns: xpos if the function can determine such a value for xpos. Otherwise, returns npos.