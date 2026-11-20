```
basic_args() noexcept;
template <class ...Args>
basic_args(const arg_store<Context,
Args...>& store);
basic_arg<Context> operator[](size_
type i) const;
};
```

Access to formatting parameters is provided via an object of type basic_args. The parameters are not copied when a basic_args object is copied.

+   • basic_args() noexcept;
+   Effects: Constructs an empty basic_args object.
+   Postcondition: (*this)[0].

+   • template <class ...Args>
+   basic_args(const arg_store<Context,
+   Args...>& store);
+   Effects: Constructs a basic_args object that gives you access to the store’s arguments.

+   • basic_arg<Context> operator[](size_type i) const;
+   Requires: i <= the basic_args object’s representation
+   of the number of formatting parameters.
+   Returns: If i is the number of arguments, a basic_arg
+   object represents an argument at index i. Otherwise,
+   an empty basic_arg object is returned.