```
void Recursive_Hanoi(int n, char from, char to, char temp)
{
/* Transfer n disks from one pole to another */
/* n= number of disks
from=origin
to=destination
temp=temporary storage */
{
if(n>0){
/* move n-1 disks from origin to temporary */ Recursive_Hanoi(n-1, from, temp, to);
/* move nth disk from origin to destination */ printf(" Move disk %d from %c to %c\n", n, from, to);
/* move n-1 disks from temporary to destination */
Recursive_Hanoi(n-1, temp, to, from);
}
return;
}
```

Please execute this program and observe the result

# Self Assessment Questions

9.__________ is a process by which a function calls itself repeatedly, until some specified condition is satisfied

10.A stopping condition must be there in a recursive definition.