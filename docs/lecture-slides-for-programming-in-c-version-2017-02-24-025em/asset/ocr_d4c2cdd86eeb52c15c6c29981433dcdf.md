+   - like non-member functions, member functions can also be qualified as **constexpr** to indicate function can be computed *at compile time* provided that all arguments to function are constant expressions
+   - some additional restrictions on constexpr member functions relative to nonmember case (e.g., cannot be virtual)
+   - constexpr member function *implicitly inline*
+   - constexpr member function *not implicitly const* (as of C++14)