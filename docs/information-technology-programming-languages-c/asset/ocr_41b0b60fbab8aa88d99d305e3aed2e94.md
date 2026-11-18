# 31.9.1 sub_match members

+   constexpr sub_match();
+   
+   1 Effects: Value-initializes the pair base class subobject and the member matched.
+   
+   difference_type length() const;
+   
+   2 Returns: matched ? distance(first, second) : 0.
+   
+   operator string_type() const;
+   
+   3 Returns: matched ? string_type(first, second) : string_type().
+   
+   string_type str() const;
+   
+   4 Returns: matched ? string_type(first, second) : string_type().
+   
+   int compare(const sub_match& s) const;
+   
+   5 Returns: str().compare(s.str()).
+   
+   int compare(const string_type& s) const;
+   
+   6 Returns: str().compare(s).
+   
+   int compare(const value_type* s) const;
+   
+   7 Returns: str().compare(s).

# 31.9.2 sub_match non-member operators

+   template <class BiIter>
+   bool operator==(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
+   
+   1 Returns: lhs.compare(rhs) == 0.
+   
+   template <class BiIter>
+   bool operator!=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
+   
+   2 Returns: lhs.compare(rhs) != 0.
+   
+   template <class BiIter>
+   bool operator<(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
+   
+   3 Returns: lhs.compare(rhs) < 0.
+   
+   template <class BiIter>
+   bool operator<=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
+   
+   4 Returns: lhs.compare(rhs) <= 0.
+   
+   template <class BiIter>
+   bool operator>(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
+   
+   5 Returns: lhs.compare(rhs) > 0.
+   
+   template <class BiIter>
+   bool operator>=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
+   
+   6 Returns: lhs.compare(rhs) >= 0.
+   
+   template <class BiIter, class ST, class SA>
+   bool operator==(
+   const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,