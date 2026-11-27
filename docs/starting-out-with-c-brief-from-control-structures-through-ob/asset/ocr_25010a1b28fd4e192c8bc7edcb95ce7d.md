22. Write a loop that will step through the array you defined in Question 21, displaying the contents of each element.

23. Declare a structure named TempScale, with the following members:
fahrenheit: a double
centigrade: a double

Next, declare a structure named Reading, with the following members:
windSpeed: an int
humidity: a double
temperature: a TempScale structure variable

Next define a Reading structure variable.

24. Write statements that will store the following data in the variable you defined in Question 23.
Wind Speed: 37 mph
Humidity: 32%
Fahrenheit temperature: 32 degrees
Centigrade temperature: 0 degrees

25. Write a function called showReading. It should accept a Reading structure variable (see Question 23) as its argument. The function should display the contents of the variable on the screen.

26. Write a function called findReading. It should use a Reading structure reference variable (see Question 23) as its parameter. The function should ask the user to enter values for each member of the structure.

27. Write a function called getReading, which returns a Reading structure (see Question 23). The function should ask the user to enter values for each member of a Reading structure, then return the structure.

28. Write a function called recordReading. It should use a Reading structure pointer variable (see Question 23) as its parameter. The function should ask the user to enter values for each member of the structure pointed to by the parameter.

29. Rewrite the following statement using the structure pointer operator:

(*ptr).windSpeed = 50;

30. Rewrite the following statement using the structure pointer operator:

*(*strPtr).num = 10;

31. Write the declaration of a union called Items with the following members:
alpha a character
num an integer
bigNum a long integer
real a float

Next, write the definition of an Items union variable.

32. Write the declaration of an anonymous union with the same members as the union you declared in Question 31.

33. Write a statement that stores the number 452 in the num member of the anonymous union you declared in Question 32.