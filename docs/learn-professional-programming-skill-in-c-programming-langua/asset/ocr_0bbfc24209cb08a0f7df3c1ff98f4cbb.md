```
else
cout<<<second[q-1]; //when 20,30,40,50,60,70,80,90
}
else
if(num >= 100 && num < 1000)
{
if(num > 100 && num <= 120) //if num is between 101 to 120
{
q = num / 100; //To pick quotient of num
r = num % 100; //To pick remainder of num
cout<<<third[q-1]<<<" "<<<first[r];
} //end of if(num <= 120)
else //else if(num > 120)
{
while(num >= 1)
{
q = num / 10;
r = num % 10;
temp[c] = r;
c++;
num = q;
}
if(temp[0] != 0 && temp[1] != 0 && temp[2] != 0)
cout<<<third[temp[c-1]-1]<<<" "<<<second[temp[c-2]-1]<<<" "<<<first [temp[c-3]];
else
if(temp[0] != 0 && temp[1] == 0 && temp[2] != 0)
cout<<<third[temp[c-1]-1]<<<" "<<<first[temp[c-3]];
else // for format 910
if(temp[0] == 0 && temp[1] != 0 && temp[2] != 0)
cout<<<third[temp[c-1]-1]<<<" "<<<second[temp[c-2]-1];
else //for format 100, 200, 300 etc
if(temp[0] == 0 && temp[1] == 0 && temp[2] != 0)
cout<<<third[temp[c-1]-1];
} //end of if(num > 100 && num < 1000)
else
if(num >= 1000 && num <= 1020)
```