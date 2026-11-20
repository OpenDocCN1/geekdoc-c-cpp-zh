+   - order of construction:
+     1. base class objects as listed in type definition left to right
+     2. data members as listed in type definition top to bottom
+     3. constructor body

+   - order of destruction is exact reverse of order of construction, namely:
+     1. destructor body
+     2. data members as listed in type definition bottom to top
+     3. base class objects as listed in type definition right to left

+   - lifetime of object begins when constructor completes

+   - constructor might throw in:
+     - constructor of base class object
+     - constructor of data member
+     - constructor body

+   - need to perform cleanup for constructor body

+   - will assume destructors do not throw (since very bad idea to throw in destructor)

+   - any exception caught in function try block of constructor or destructor rethrown implicitly (at end of catch block)