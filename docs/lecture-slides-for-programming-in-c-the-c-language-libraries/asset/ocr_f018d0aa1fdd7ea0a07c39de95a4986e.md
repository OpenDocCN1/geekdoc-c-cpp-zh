# The std::pair Class Template

+   - collection of two heterogeneous objects
+   - pair declared as:
+     ```
+     template <class T1, class T2>
+     struct pair;
+     ```
+   - T1: type of first element in pair
+   - T2: type of second element in pair
+   - first and second elements accessible via data members first and second, respectively
+   - elements of pair can also be accessed with std::get function template
+   - pair can be created with std::make_pair function template
+   - pair is effectively equivalent to std::tuple (to be discussed shortly) with two elements