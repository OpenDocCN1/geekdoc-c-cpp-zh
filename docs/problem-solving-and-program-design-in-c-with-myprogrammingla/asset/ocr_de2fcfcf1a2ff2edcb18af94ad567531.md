# FIGURE 8.18 (continued)

```
53. #define NOT_FOUND -1 /* Value returned by search function if target
54. not found */
55. 
56. /*
57. * Searches for target item in first n elements of array arr
58. * Returns index of target or NOT_FOUND
59. * Pre: target and first n elements of array arr are defined and n>0
60. */
61. int
62. search(const char *arr[], /* array to search */
63. const char *target, /* value searched for */
64. int n) /* number of array elements to search */
65. {
66. int i,
67. found = 0, /* whether or not target has been found */
68. where; /* index where target found or NOT_FOUND */
69. 
70. /* Compares each element to target */
71. i = 0;
72. while (!found && i < n) {
73. if (strcmp(arr[i], target) == 0)
74. found = 1;
75. else
76. ++i;
77. }
78. 
79. /* Returns index of element matching target or NOT_FOUND */
80. if (found)
81. where = i;
82. else
83. where = NOT_FOUND;
84. return (where);
85. }
86. 
87. /*
88. * Converts date represented as a string containing a month name to
89. * three integers representing month, day, and year
90. */
91. void
```