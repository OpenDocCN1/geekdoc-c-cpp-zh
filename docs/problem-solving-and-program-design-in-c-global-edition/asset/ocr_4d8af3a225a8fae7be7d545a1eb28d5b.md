of connection time used in a month. The function should also calculate the average cost per hour of the time used (rounded to the nearest cent), so use two output parameters to send back these results. Write a second function round_money that takes a real number as an input argument and returns as the function value the number rounded to two decimal places. Write a main function that takes data from an input file usage.txt and produces an output file charges.txt. The data file format is as follows:

Line 1: current month and year as two integers
Other lines: customer number (a five-digit number) and number of hours used
Here is a sample data file and the corresponding output file:

```
Data file usage.txt
10 2009
15362 4.2
42768 11.1
11111 9.9
```

```
Output file charges.txt
Charges for 10/2009

Customer   Hours used   Charge per hour   Average cost
15362      4.2          7.99              1.90
42768      11.1         11.97             1.08
11111      9.9          7.99              0.81
```

9. When an aircraft or an automobile is moving through the atmosphere, it must overcome a force called drag that works against the motion of the vehicle. The drag force can be expressed as

```
F = 1/2 CD x A x p x V^2
```

where F is the force (in newtons), CD is the drag coefficient, A is the projected area of the vehicle perpendicular to the velocity vector (in m^2), p is the density of the gas or fluid through which the body is traveling (kg/m^3), and V is the body's velocity. The drag coefficient CD has a complex derivation and is frequently an empirical quantity. Sometimes the drag coefficient has its own dependencies on velocities. For an automobile, the range is from approximately 0.2 (for a very streamlined vehicle) through about 0.5. For simplicity, assume a streamlined passenger vehicle is moving through air at sea level (where p = 1.23 kg/m^3). Write a program that allows a user to input A and CD interactively and calls a function to compute and return the drag force. Your