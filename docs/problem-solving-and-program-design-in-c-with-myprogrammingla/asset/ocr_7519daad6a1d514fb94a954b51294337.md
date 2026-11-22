6. How is an actual backslash represented in a C program?

7. A sparse matrix is one in which a large number of the elements are zero. Write a void function store_sparse that writes to a binary file a compressed representation of a 50 x 50 sparse matrix of type int. The function's parameters are the file pointer and the matrix. The function should store only the nonzero matrix values, writing for each of these a record containing three components: Row subscript, column subscript, and value.

8. How would the prototype of function store_sparse be different if its purpose were to write the sparse matrix representation to a text file (see Review Question 7)? Discuss the implications of your answer.

# Programming Projects

1. You are developing a database of measured meteorological data for use in weather and climate research. Define a structure type measured_data_t with components site_id_num (a four-digit integer), wind_speed, day_of_month, and temperature. Each site measures its data daily, at noon local time. Write a program that inputs a file of measured_data_t records and determines the site with the greatest variation in temperature (defined here as the biggest difference between extrema) and the site with the highest average wind speed for all the days in the file. You may assume that there will be at most ten sites. Test the program on the following July daily data collected over one week at three sites:

| ID | Day | Wind Speed (knots) | Temperature (deg C) |
|---|---|---|---|
| 2001 | 10 | 11 | 30 |
| 2001 | 11 | 5 | 22 |
| 2001 | 12 | 18 | 25 |
| 2001 | 13 | 16 | 26 |
| 2001 | 14 | 14 | 26 |
| 2001 | 15 | 2 | 25 |
| 2001 | 16 | 14 | 22 |
| 3345 | 10 | 8 | 29 |
| 3345 | 11 | 5 | 23 |
| 3345 | 12 | 12 | 23 |
| 3345 | 13 | 14 | 24 |
| 3345 | 14 | 10 | 24 |