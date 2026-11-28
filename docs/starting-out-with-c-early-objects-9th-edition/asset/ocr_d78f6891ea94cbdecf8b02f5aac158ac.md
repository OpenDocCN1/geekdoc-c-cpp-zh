+   3.19 total = subtotal = tax = shipping = 0;

+   3.20
+   A) x += 6;
+   B) amount -= 4;
+   C) y *= 4;
+   D) total /= 27;
+   E) x %= 7;
+   F) x += (y * 5);
+   G) total -= (discount * 4);
+   H) increase *= (salesRep * 5);
+   I) profit /= (shares - 1000);

+   3.21
+   3
+   11
+   1

+   3.22
+   A) cout << fixed << setprecision(2);
+      cout << setw(9) << 34.789;
+   B) cout << fixed << showpoint
+      << setprecision(3);
+      cout << setw(5) << 7.0;
+   C) cout << fixed << setw(5) << 5.789e12;
+   D) cout << left << setw(7) << 67;

```
3.23 #include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const double PI = 3.14159;
   double degrees, radians;
   cout << "Enter an angle in degrees and I will convert it\n";
   cout << "to radians for you: ";
   cin >> degrees;
   radians = degrees * PI / 180;
   cout << degrees << " degrees is equal to ";
   cout << fixed << showpoint << setprecision(4);
   cout << left << setw(7) << radians << " radians.\n ";
   return 0;
}
```

+   3.24 No. A space is needed for a fifth character, to hold the null terminator.

+   3.25
+   A) Legal (Though no embedded blanks can be input)
+   B) Illegal (This works for C-strings only)
+   C) Legal
+   D) Legal

+   3.26
+   A) Legal (Though no embedded blanks can be input)
+   B) Legal
+   C) Legal
+   D) Illegal (Arrays cannot be assigned to variables like this. Use strcpy().)