# # Overload Resolution and Substitution Failure

+   - when creating candidate set (of functions) for overload resolution, some or all candidates of that set may be result of instantiated templates with template arguments substituted for corresponding template parameters
+   - process of substituting template arguments for corresponding template parameters can lead to invalid code
+   - if certain types of invalid code result from substitution in any of following, substitution failure said to occur:
+       - all types used in function type (i.e., return type and types of all parameters)
+       - all types used in template parameter declarations
+       - all expressions used in function type
+       - all expressions used in template parameter declaration
+   - substitution failure not treated as error
+   - instead, substitution failure simply causes overload to be removed from candidate set
+   - this behavior often referred to by term “substitution failure is not an error (SFINAE)”
+   - SFINAE behavior often exploited in template metaprogramming