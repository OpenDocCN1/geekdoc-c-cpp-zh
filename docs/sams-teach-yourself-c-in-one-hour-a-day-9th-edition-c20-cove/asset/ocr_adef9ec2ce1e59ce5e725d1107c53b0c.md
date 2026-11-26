```
16: {
17:     ostringstream formattedDate; // assists string construction
18:     formattedDate << month << " / " << day << " / " << year;
19:
20:     dateInString = formattedDate.str();
21:     return dateInString.c_str();
22: }
23:
24: int main ()
25: {
26:     Date holiday (12, 25, 2021);
27:
28:     cout << "Holiday is on: " << holiday << endl;
29:
30:     // string strHoliday (holiday); // OK!
31:
32:     strHoliday = Date(11, 11, 2021); // also OK!
33:
34:     return 0;
35: }
```

# Output

Holiday is on: 12 / 25 / 2021

# Analysis

The benefit of implementing the operator `const char*`, as shown in Lines 15 to 23, is visible in line 29 in `main()`. Now, an instance of the `Date` class can be used directly in a `cout` statement because `cout` understands `const char*`. The compiler automatically uses the output of the appropriate (and, in this case, the only available) operator in feeding it to `cout`, which displays the date on the screen. In your implementation of the operator `const char*`, you use `std::ostringstream` to convert the member integers into a `std::string` object, as shown in Line 18. You could instead directly return `formattedDate.str()`, but you store a copy in the private member `Date::dateInString` in Line 20 because `formattedDate`, as a local variable, is destroyed when the operator returns. So, the pointer returned by `formattedDate.c_str()` would be invalidated on function return. `std::string::c_str()`, used in Line 21, returns the C-style `const char*` equivalent of the contents in the string object.

The `const char*` operator opens up new possibilities in terms of consuming the `Date` class. It allows you to even assign an instance of the `Date` class directly to a string:

```
string strHoliday (holiday);
strHoliday = Date(11, 11, 2021);
```