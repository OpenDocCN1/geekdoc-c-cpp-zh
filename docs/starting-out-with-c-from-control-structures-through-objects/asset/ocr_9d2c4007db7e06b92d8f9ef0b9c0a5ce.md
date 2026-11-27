# Program 8-6 (continued)

```
127 void showTotals(const double sales[], const int units[], int num)
128 {
129 int totalUnits = 0;
130 double totalSales = 0.0;
131
132 for (int index = 0; index < num; index++)
133 {
134 totalUnits += units[index];
135 totalSales += sales[index];
136 }
137 cout << "Total Units Sold: " << totalUnits << endl;
138 cout << "Total Sales: $" << totalSales << endl;
139 }
```

# Program Output

| Product Number | Sales |
| :--- | :--- |
| 914 | $10903.90 |
| 918 | $ 9592.15 |
| 917 | $ 8712.30 |
| 919 | $ 8594.55 |
| 921 | $ 7355.40 |
| 915 | $ 6219.20 |
| 922 | $ 3593.40 |
| 916 | $ 2406.65 |
| 920 | $ 1450.15 |
| Total Units Sold: | 3406 |
| Total Sales: | $58827.70 |

# 8.5 If You Plan to Continue in Computer Science: Sorting and Searching vectors (Continued from Section 7.12)

**CONCEPT:** The sorting and searching algorithms you have studied in this chapter may be applied to STL vectors as well as arrays.

Once you have properly defined an STL vector and populated it with values, you may sort and search the vector with the algorithms presented in this chapter. Simply substitute the vector syntax for the array syntax when necessary. Program 8-7, which illustrates this, is a modification of the case study in Program 8-6.