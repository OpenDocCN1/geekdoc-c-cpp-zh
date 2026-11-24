# Program 6 | The velocity of an object is given in km/hr. Write a C program to convert the given velocity from km/hr to m/sec

Algorithm:
Step 1: Start
Step 2: Input the velocity (velkm) given in km/hr
Step 3: velocity in m/sec (velm) = velkm*5/18
Step 4: Print velocity in m/sec (velm)
Step 5: Stop

| PE 1-6.c | Flow chart depicting the flow of control in program | Output window |
|---|---|---|
| 1 /*Convert units of velocity<br>2 #include<stdio.h><br>3 main()<br>4 {<br>5 float velkm, velm;<br>6 printf("Enter velocity in km/hr\n");<br>7 scanf("%f",&velk);<br>8 velm=velk*5/18;<br>9 printf("Equivalent velocity is %f m/sec",velm);<br>10 } | Start<br>↓<br>Input velocity<br>(velk) in km/hr<br>↓<br>velm=velkm*5/18<br>↓<br>Print velm<br>↓<br>Stop | Enter velocity in km/hr 12<br>Equivalent velocity is 3.333333 m/sec |

# Program 7 | An object undergoes uniformly accelerated motion. The initial velocity (u) of the object and the acceleration (a) are known. Write a C program to find the velocity (v) of the object after time t

Algorithm:
Step 1: Start
Step 2: Input the initial velocity (u) and acceleration (a) of the object in SI units
Step 3: Input the time (t) after which velocity is to be computed
Step 4: Velocity v = u+a*t
Step 5: Print value of velocity (v)
Step 6: Stop

| PE 1-7.c | Output window |
|---|---|
| 1 //Compute velocity after time t<br>2 #include<stdio.h><br>3 main()<br>4 {<br>5 float u, v, a, t;<br>6 printf("Enter the value of initial velocity in m/s\n");<br>7 scanf("%f",&u);<br>8 printf("Enter the amount of acceleration\n");<br>9 scanf("%f",&a);<br>10 printf("Enter the time in sec.\n");<br>11 scanf("%f",&t);<br>12 v=u+a*t;<br>13 printf("Velocity after %f sec is %f2 m/s\n",v);<br>14 } | Enter the value of initial velocity in m/s 2.4<br>Enter the amount of acceleration 4<br>Enter the time in sec. 2<br>Velocity after 2.000 sec is 10.40 m/s |