+   - during construction of object, all of its base class objects constructed first

+   - order of construction:
+     1. base class objects as listed in type definition left to right
+     2. data members as listed in type definition top to bottom
+     3. constructor body

+   - order of destruction is exact reverse of order of construction, namely:
+     1. destructor body
+     2. data members as listed in type definition bottom to top
+     3. base class objects as listed in type definition right to left