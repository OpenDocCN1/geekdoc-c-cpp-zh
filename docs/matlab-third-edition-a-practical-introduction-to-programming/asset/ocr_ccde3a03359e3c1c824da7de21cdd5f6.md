Create a table showing WCFs for temperatures ranging from –20 to 55 in steps of five, and wind speeds ranging from 0 to 55 in steps of five. Write this to a file wcftable.dat.

20. Write a script that will loop to prompt the user for n circle radii. The script will call a function to calculate the area of each circle and will write the results in sentence form to a file.

21. Create a data file that has points in a three-dimensional space stored in the following format:

```
x 2.2 y 5.3 z 1.8
```

Do this by creating x, y, and z vectors, and then use fprintf to create the file in the specified format.

22. A file stores sales data (in millions) by quarters. For example, the format may look like this:

```
201201 4.5
201202 5.2
```

Create the described file and then append the next quarter's data to it.

23. Create a file that has some college department names and enrollments. For example, it might look like this:

```
Aerospace 201
Mechanical 66
```

Write a script that will read the information from this file and create a new file that has just the first four characters from the department names, followed by the enrollments. The new file will be in this form:

```
Aero 201
Mech 66
```

24. An engineering corporation has a data file "vendorcust.dat", which has names of its vendors and customers for various products, along with a title line. The format is that every line has the vendor name and then the customer name, separated by one space. For example, it might look like this (although you cannot assume the length):

```
>> type vendorcust.dat
Vendor Customer
Acme XYZ
Tulip2you Flowers4me
Flowers4me Acme
XYZ Carteslan
```

The "Acme" company wants a little more zing in their name, however, so they've changed it to "Zowie"; now this data file has to be modified. Write a script that will read in from the "vendorcust.dat" file and replace all occurrences of "Acme" with "Zowie", writing this to a new file called "newwc.dat".