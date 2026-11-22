data (first parameter), the function also displays in whole thousands the unit totals (second parameter) and the quarterly totals (third parameter). The column headings are displayed by repeated calls to function `display_quarter`, whose code is also part of Fig. 7.26. The row labels require a similar function `display_unit`, which is left as an exercise for you.

# FIGURE 7.26 Function display_table and Helper Functions display_quarter and whole_thousands

```
1. /*
2. * Displays the revenue table data (rounded to whole thousands) in table
3. * form along with the row and column sums (also rounded).
4. * Pre: revenue, unit_totals, quarter_totals, and num_rows are defined.
5. * Post: Values stored in the three arrays are displayed rounded to
6. * whole thousands.
7. */
8. void
9. display_table(double revenue[][NUM_QUARTERS], /* input */
10. const double unit_totals[], /* input */
11. const double quarter_totals[], /* input */
12. int num_rows) /* input */
13. {
14. unit_t unit;
15. quarter_t quarter;
16.
17. /* Display heading */
18. printf("*%34cREVENUE SUMMARY*\n%34c---------------------------\n", ' ', ' ');
19. printf("*%4s11c", "Unit*", ' ');
20. for (quarter = summer; quarter <= spring; ++quarter){
21. display_quarter(quarter);
22. printf("*%8c", ' ');
23. }
24. printf("TOTAL*\n");
25. printf("-----------------------------------------------\n");
26. printf("\n");
27.
28. /* Display table */
29. for (unit = emerg; unit <= psych; ++unit) {
30. display_unit(unit);
31. printf(" ");
```