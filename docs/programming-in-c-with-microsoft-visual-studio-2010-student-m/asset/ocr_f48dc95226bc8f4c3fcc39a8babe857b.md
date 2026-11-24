+   - Always use the generic interfaces in preference to nongeneric interfaces when you develop a custom collection class.

# # Best Practices Related to Implementing Enumerators

Supplement or modify the following best practices for your own work situations:

+   - Implement the IEnumerable<T> interface to define a default enumerator for your type.

+   - Expose additional enumerators by using a property or a method in your custom collection class.

+   - Implement enumerators by using iterators to minimize the possibility of errors in your code.