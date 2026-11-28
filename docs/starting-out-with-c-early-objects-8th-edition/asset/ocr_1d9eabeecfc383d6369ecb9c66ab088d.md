+   14. The ______ function copies, at most, n number of characters from one string to another.
+   15. The ______ function returns the value of a string converted to an integer.
+   16. The ______ function returns the value of a string converted to a long integer.
+   17. The ______ function returns the value of a string converted to a double.
+   18. The ______ function converts an integer to a string.

# Algorithm Workbench

+   19. Write a function whose prototype is
+   
+   char lastChar(const char *str)
+   
+   that takes a nonempty C-string as parameter and returns the last character in the string. For example, the call lastChar("abc") will return the character c.

# Predict the Output

+   20. #include <iostream>
+   using namespace std;
+   int main()
+   {
+       cout << ("hello")[1];
+       return 0;
+   }
+   
+   21. #include <iostream>
+   using namespace std;
+   int main()
+   {
+       cout << *("hello");
+       return 0;
+   }
+   
+   22. #include <iostream>
+   using namespace std;
+   int main()
+   {
+       cout << *("C++ is fun" + 5);
+       return 0;
+   }
+   
+   23. #include <iostream>
+   #include <string>
+   using namespace std;
+   int main()
+   {
+       cout << string("fantastic").size();
+       return 0;
+   }
+   
+   24. #include <iostream>
+   #include <cstring>
+   using namespace std;
+   int main()
+   {
+       cout << strcmp("a", "b");
+       return 0;
+   }