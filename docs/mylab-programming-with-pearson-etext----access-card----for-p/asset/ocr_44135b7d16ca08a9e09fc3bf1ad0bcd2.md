+   2. sqrt(x + y)
+   pow(x, y + 7)
+   sqrt(area + fudge)
+   sqrt(time + tide)/nobody
+   (-b + sqrt(b * b - 4 * a * c))/(2 * a)
+   abs(x - y) or labs(x - y) or fabs(x - y)

+   3. //Computes the square root of 3.14159.
+   #include <iostream>
+   #include <cmath>//provides sqrt and PI.
+   using namespace std;
+   int main()
+   {
+     cout << "The square root of " >> PI
+          << sqrt(PI) << endl;
+     return 0;
+   }

+   4. a. //To determine whether the compiler will tolerate
+         //spaces before the # in the #include:
+         #include <iostream>
+         using namespace std;
+         int main()
+         {
+           cout << "hello world" << endl;
+           return 0;
+         }
+      b. //To determine if the compiler will allow spaces
+         between the # and include in the #include:
+         # include<iostream>
+         using namespace std;
+         //The rest of the program can be identical to the above.

+   5. Wow

+   6. The function declaration is:
+   int sum(int n1, int n2, int n3);
+   //Returns the sum of n1, n2, and n3.
+   
+   The function definition is:
+   int sum(int n1, int n2, int n3)
+   {
+     return (n1 + n2 + n3);
+   }