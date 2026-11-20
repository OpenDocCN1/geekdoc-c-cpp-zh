# # Trailing Return-Type Syntax

+   - with trailing return-type syntax, return type comes after parameter declarations and auto used as placeholder for where return type would normally be placed

+   - trailing return-type syntax for function declaration:
+   
+      auto function_name(parameter_declarations) -> return_type;

+   - examples of function declarations:
+   
+      auto min(int, int) -> int;
+      auto square(double) -> double;

+   - trailing return-type syntax for function definition:
+   
+      auto function_name(parameter_declarations) -> return_type
+      {
+      statements
+      }

+   - examples of function definitions:
+   
+      auto min(int x, int y) -> int
+      {return x < y ? x : y;}
+      auto square(double x) -> double {return x * x;}