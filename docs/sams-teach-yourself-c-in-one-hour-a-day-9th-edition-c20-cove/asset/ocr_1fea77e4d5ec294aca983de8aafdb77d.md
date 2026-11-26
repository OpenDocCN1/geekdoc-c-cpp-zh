```
20: {
21:     // years are identical, compare months
22:     if (month < rhs.month)
23:         return std::strong_ordering::less;
24:     else if (month > rhs.month)
25:         return std::strong_ordering::greater;
26:     else
27:     {
28:         // months are identical, compare days
29:         if (day < rhs.day)
30:             return std::strong_ordering::less;
31:         else if (day > rhs.day)
32:             return std::strong_ordering::greater;
33:         else
34:             return std::strong_ordering::equal;
35:     }
36: }
37: };
38:
39: int main()
40: {
41:     cout << "Enter a date: month, day & year" << endl;
42:     int month, day, year;
43:     cin >> month;
44:     cin >> day;
45:     cin >> year;
46:     Date date1(month, day, year);
47:
48:     cout << "Enter another date: month, day & year" << endl;
49:     cin >> month;
50:     cin >> day;
51:     cin >> year;
52:     Date date2(month, day, year);
53:
54:     auto result = date1 <=> date2;
55:
56:     if (result < 0)
57:         cout << "Date 1 occurs before Date 2" << endl;
58:     else if (result > 0)
59:         cout << "Date 1 occurs after Date 2" << endl;
60:     else
61:         cout << "Dates are equal" << endl;
62:
63:     return 0;
64: }
```