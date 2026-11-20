# Delete Expressions (Continued 1)

+   single object created by new expression must be deleted with single-object delete expression

+   array created by new expression must be deleted with array delete expression

+   examples of delete expressions:
+   ```cpp
+   int *ip = new int(42);
+   delete ip;
+   std::vector<int> *vp = new std::vector<int>;
+   delete vp;
+   std::string* asp = new std::string[1024];
+   delete[] asp;
+   ```

+   examples of incorrect delete expressions:
+   ```cpp
+   std::string* sp = new std::string;
+   delete[] sp;
+   // ERROR: must use single-object delete expression
+   std::string* asp = new std::string[1024];
+   delete asp;
+   // ERROR: must use array delete expression
+   ```