+   10. Correct the following code so that it reads and finds the sum of 20 numbers: (2, 3)
+   
+   ```cpp
+   int count = 0;
+   int sum = 0;
+   cin >> num;
+   while (count <= 20);
+   {
+       cin >> num;
+       count++;
+       sum = sum + count;
+   }
+   ```

+   11. Consider the following program: (2, 3)
+   
+   ```cpp
+   #include <iostream>
+   using namespace std;
+   int main()
+   {
+       int num1, num2;
+       int temp = 0;
+       cout << "Enter two integers: ";
+       cin >> num1 >> num2 ;
+       cout << endl ;
+       while (num1 % 3 != 0 && num2 % 5)
+       {
+           temp = num1 + num2;
+           num1 = num2;
+           num2 = temp;
+           cout << temp << " ";
+       }
+       cout << endl;
+       return 0;
+   }
+   ```
+   
+   a. What is the output if the input is 10 17?
+   b. What is the output if the input is –4 11?
+   c. What is the output if the input is 2 29?
+   d. What is the output if the input is 7 43?

+   12. Suppose that the input is:
+   
+   58 23 46 75 98 150 12 176 145 –999
+   
+   What is the output of the following program? (2, 3)
+   
+   ```cpp
+   #include <iostream>
+   using namespace std;
+   ```