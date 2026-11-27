3 Each conversion in Table 13 also has an associated rank (Exact Match, Promotion, or Conversion). These are used to rank standard conversion sequences (13.3.3.2). The rank of a conversion sequence is determined by considering the rank of each conversion in the sequence and the rank of any reference binding (13.3.3.1.4). If any of those has Conversion rank, the sequence has Conversion rank; otherwise, if any of those has Promotion rank, the sequence has Promotion rank; otherwise, the sequence has Exact Match rank.

# Table 13 — Conversions

| Conversion | Category | Rank | Subclause |
| :--- | :--- | :--- | :--- |
| No conversions required | Identity | | |
| Lvalue-to-rvalue conversion | \multirow{4}{*}{Lvalue Transformation} | \multirow{4}{*}{Exact Match} | 4.1 |
| Array-to-pointer conversion | | | 4.2 |
| Function-to-pointer conversion | | | 4.3 |
| Qualification conversions | \multirow{3}{*}{Qualification Adjustment} | | 4.5 |
| Function pointer conversions | | | 4.13 |
| Integral promotions | \multirow{3}{*}{Promotion} | Promotion | 4.6 |
| Floating-point promotion | | | 4.7 |
| Integral conversions | \multirow{7}{*}{Conversion} | \multirow{7}{*}{Conversion} | 4.8 |
| Floating-point conversions | | | 4.9 |
| Floating-integral conversions | | | 4.10 |
| Pointer conversions | | | 4.11 |
| Pointer to member conversions | | | 4.12 |
| Boolean conversions | | | 4.14 |

# 13.3.3.1.2 User-defined conversion sequences [over.ics.user]

+   1 A user-defined conversion sequence consists of an initial standard conversion sequence followed by a user-defined conversion (12.3) followed by a second standard conversion sequence. If the user-defined conversion is specified by a constructor (12.3.1), the initial standard conversion sequence converts the source type to the type required by the argument of the constructor. If the user-defined conversion is specified by a conversion function (12.3.2), the initial standard conversion sequence converts the source type to the implicit object parameter of the conversion function.

+   2 The second standard conversion sequence converts the result of the user-defined conversion to the target type for the sequence. Since an implicit conversion sequence is an initialization, the special rules for initialization by user-defined conversion apply when selecting the best user-defined conversion for a user-defined conversion sequence (see 13.3.3 and 13.3.3.1).

+   3 If the user-defined conversion is specified by a specialization of a conversion function template, the second standard conversion sequence shall have exact match rank.

+   4 A conversion of an expression of class type to the same class type is given Exact Match rank, and a conversion of an expression of class type to a base class of that type is given Conversion rank, in spite of the fact that a constructor (i.e., a user-defined conversion function) is called for those cases.

# 13.3.3.1.3 Ellipsis conversion sequences [over.ics.ellipsis]

+   1 An ellipsis sequence occurs when an argument in a function call is matched with the ellipsis parameter specification of the function called (see 5.2.2).

# 13.3.3.1.4 Reference binding [over.ics.ref]

+   1 When a parameter of reference type binds directly (8.6.3) to an argument expression, the implicit conversion sequence is the identity conversion, unless the argument expression has a type that is a derived class of the