+   - syntax for partial specialization of class template:
+     ```
+     template <parameter_list> class_key
+     class_name <argument_list> declaration
+     ```

+   - syntax for partial specialization of variable template:
+     ```
+     template <parameter_list> type_name
+     variable_name <argument_list> declaration
+     ```

+   - class_key: class or struct keyword (for class template)

+   - class_name: class being specialized (for class template)

+   - type_name: type of variable (for variable template)

+   - variable_name: variable being specialized (for variable template)

+   - argument_list: template argument list

+   - declaration: declaration of templated entity (e.g., class, variable)

+   - example:
+     ```
+     // unspecialized template
+     template <class T, int N> class Widget { /* ... */ };
+     
+     // partial specialization of template
+     // (for when first template parameter is bool)
+     template <int N> class Widget<bool, N> { /* ... */ };
+     ```