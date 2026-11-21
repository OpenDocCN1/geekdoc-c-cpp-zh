```
>> x = 1:5;
>> y = [0 -2 4 11 3];
>> z = -2:2:10;
>> plot3(x,y,z,'k*')
>> grid
>> xlabel('x')
>> ylabel('y')
>> zlabel('z')
>> title('3D Plot')
```

For the bar3 and bar3h functions, y and z vectors are passed and the function shows 3D bars as shown, for example, for bar3 in Figure 11.9.

```
>> y = 1:6;
>> z = [33 11 5 9 22 30];
>> bar3(y,z)
>> xlabel('x')
>> ylabel('y')
>> zlabel('z')
>> title('3D Bar')
```

A matrix can also be passed—for example, a 5 x 5 spiral matrix (which "spirals" the integers 1 to 25 or more generally from 1 to n^2 for spiral(n)) as shown in Figure 11.10.

![](bbox=[0.1, 0.58, 0.42, 0.92])

![](bbox=[0.53, 0.58, 0.91, 0.92])