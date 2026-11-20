# # Delete Expressions

+   - delete expression used to destroy object or array of objects created by new expression and deallocate associated memory

+   - delete expression has one of two forms:
+     scope_prefix delete expr
+     scope_prefix delete [ ] expr

+   - scope_prefix: optional unary :: operator which controls lookup of deallocation function

+   - expr: pointer to object or array previously created by new expression or null pointer

+   - first form (sometimes called single-object delete expression) is used to dispose of single object obtained from new expression

+   - second form (sometimes called array delete expression) is used to dispose of array of objects obtained from new expression

+   - delete expression has void type

+   - if expr is null pointer, evaluation of delete expression effectively does nothing (i.e., no destructors called and no deallocation function called)