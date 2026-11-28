# Starting with Array Element 1

Some instructors prefer that you not use array element 0 and, instead, begin storing the actual data in element 1 when you are modeling something in the real world that logically begins with 1. The months of the year are a good example. In this case you would declare the name and days arrays to each have 13 elements and would initialize them like this:

```
string name[NUM_MONTHS+1] = {
    " ", "January", "February", "March", "April",
    "May", "June", "July", "August",
    "September", "October", "November", "December" };

```

```
int days[NUM_MONTHS+1] = {0, 31, 28, 31, 30,
    31, 30, 31, 31,
    30, 31, 30, 31};

```

Notice that array element 0 is not used. It just holds a dummy value. This allows the name of the first month, January, to be stored in name[1], the name of the second month, February, to be stored in name[2], and so on. Likewise, the number of days in January is found in days[1], the number of days in February in days[2], and so on.

Here is what the loop found in lines 22 through 26 of Program 8-6 would look like if the arrays were defined and initialized as we have done here. It displays the contents of array elements 1 through 12, instead of elements 0 through 11 as before.

```
for (int month = 1; month <= NUM_MONTHS; month++)
{
    cout << setw(9) << left << name[month] << " has ";
    cout << days[month] << " days.\n";
}

```

If the actual data is stored beginning with element 1, it is also not necessary to offset array subscripts by 1 to locate a particular piece of data. Here is what the loop in lines 26 and 27 of Program 8-7 that lists each month number with its name would look like:

```
for (int month = 1; month <= NUM_MONTHS; month++)
    cout << setw(2) << month << " " << name[month] << endl;

```

And lines 34 and 35 of Program 8-7 that display the number of days in a month selected by the user would look like this:

```
cout << "The month of " << name[choice] << " has "
    << days[choice] << "\n";

```

Versions of Programs 8-5, 8-6, and 8-7 that store data values beginning with element 1 can be found in the Chapter 8 programs folder on the book's companion website in files pr8-05B.cpp, pr8-06B.cpp, and pr8-07B.cpp, respectively.

# Partial Array Initialization

When an array is being initialized, C++ does not require a value for every element. It's possible to only initialize part of an array, like this:

```
int numbers[7] = {1, 2, 4, 8};

```

This definition only initializes the first four elements of a seven-element array, as illustrated in Figure 8-10.