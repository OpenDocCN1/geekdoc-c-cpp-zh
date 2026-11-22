# FIGURE 6.15 (continued)

```
40. scanf_fraction(&n2, &d2);
41.
42. /* Computes the result */
43. switch (op) {
44. case '+':
45. add_fractions(n1, d1, n2, d2, &n_ans, &d_ans);
46. break;
47.
48. case '-':
49. add_fractions(n1, d1, -n2, d2, &n_ans, &d_ans);
50. break;
51.
52. case '*':
53. multiply_fractions(n1, d1, n2, d2, &n_ans, &d_ans);
54. break;
55.
56. case '/':
57. multiply_fractions(n1, d1, d2, n2, &n_ans, &d_ans);
58. }
59. reduce_fraction(&n_ans, &d_ans);
60.
61. /* Displays problem and result */
62. printf("\n");
63. print_fraction(n1, d1);
64. printf(" %c ", op);
65. print_fraction(n2, d2);
66. printf(" = ");
67. print_fraction(n_ans, d_ans);
68.
69. /* Asks user about doing another problem */
70. printf("\n\nDo another problem? (y/n)> ");
71. scanf(" %c", &again);
72. } while (again == 'y' || again == 'Y');
73. return (0);
74. }
75.
76. /* Insert function scan_fraction from Fig. 6.10 here. */
77.
78. /*
79. * Gets and returns a valid arithmetic operator. Skips over newline
* characters and permits reentry of operator in case of error. (continued)
```