# FIGURE 10.12 (continued)

```
78. return (0);
79. }
80.
81. /*
82. * Gets data from a file to fill output argument
83. * Returns standard error code: 1 => successful input, 0 => error,
84. * negative EOF value => end of file
85. */
86. int
87. fscan_unit(FILE *filep, /* input - input file pointer */
88. unit_t *unitp) /* output - unit_t structure to fill */
89. {
90. int status;
91.
92. status = fscanf(filep, "%s%s%s%lf", unitp->name,
93. unitp->abbrev,
94. unitp->class,
95. &unitp->standard);
96.
97. if (status == 4)
98. status = 1;
99. else if (status == EOF)
100. status = 0;
101.
102. return (status);
103. }
104.
105. /*
106. * Opens database file units.txt and gets data to place in units until end
107. * of file is encountered. Stops input prematurely if there are more than
108. * unit_max data values in the file or if invalid data is encountered.
109. */
110. void
111. load_units(int unit_max, /* input - declared size of units */
112. unit_t units[], /* output - array of data */
113. int *unit_size) /* output - number of data values
114. stored in units */
115. {
```