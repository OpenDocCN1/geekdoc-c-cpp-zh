```
using std::cin;
using std::cout;
using std::endl;

int main()
{
   double value(0.0);     // Value entered stored here
   double sum(0.0);       // Total of values accumulated here
   int i(0);              // Count of number of values
   char indicator('n');   // Continue or not?

   for(;;)                // Indefinite loop
   {
      cout << endl
           << "Enter a value: ";  // Read a value
      cin >> value;              // Increment count
      ++i;                       // Add current input to total
      sum += value;

      cout << endl
           << "Do you want to enter another value (enter y or n)? ";
      cin >> indicator;          // Read indicator
      if ((indicator == 'n') || ((indicator == 'N'))) // Exit from loop
         break;
   }

   cout << endl
        << "The average of the " << i
        << " values you entered is " << sum/i << "."
        << endl;
   return 0;
}
```

# How It Works

This program computes the average of an arbitrary number of values. After each value is entered, you need to indicate whether you want to enter another value, by entering a single character, y or n. Typical output from executing this example is:

+   Enter a value: 10
+   Do you want to enter another value (enter y or n)? y
+   Enter a value: 20
+   Do you want to enter another value (enter y or n)? y
+   Enter a value: 30
+   Do you want to enter another value (enter y or n)? n
+   The average of the 3 values you entered is 20.