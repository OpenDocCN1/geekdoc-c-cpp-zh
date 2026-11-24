# # Drill

+   1. Define template<class T> struct S ( T val; );.
+   2. Add a constructor; so that you can initialize with a T.
+   3. Define variables of types S<int>, S<char>, S<double>, S<string>, and S<vector<int>>; initialize them with values of your choice.
+   4. Read those values and print them.
+   5. Add a function template get() that returns a reference to val.
+   6. Put the definition of get() outside the class.
+   7. Make val private.
+   8. Do 4 again using get().
+   9. Add a set() function template so that you can change val.
+   10. Replace get() and set() with an operator[].
+   11. Provide const and non-const versions of operator[].
+   12. Define a function template<class T> read_val(T& v) that reads from cin into v.
+   13. Use read_val() to read into each of the variables from 3 except the S<vector<int>> variable.
+   14. Bonus: Define template<class T> ostream& operator<<(ostream&, vector<T>&) so that read_val() will also handle the S< vector<int> > variable.

Remember to test after each step.

# # Review

+   1. Why would we want to change the size of a vector?
+   2. Why would we want to have different element types for different vectors?
+   3. Why don't we just always define a vector with a large enough size for all eventualities?
+   4. How much spare space do we allocate for a new vector?
+   5. When must we copy vector elements to a new location?
+   6. Which vector operations can change the size of a vector after construction?
+   7. What is the value of a vector after a copy?
+   8. Which two operations define copy for vector?
+   9. What is the default meaning of copy for class objects?
+   10. What is a template?
+   11. What are the two most useful types of template arguments?
+   12. What is generic programming?
+   13. How does generic programming differ from object-oriented programming?