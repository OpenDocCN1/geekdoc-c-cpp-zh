```
ip[c] = '1';
c++;
}
//end of while
ip[c] = '\0';    //assign null in the last index
for(int i = c; i >= 0; i--)
cout<<ip[i];    //print the values in reverse order
}
```

# Program # 12

Write a general program that adds two or more binary numbers according to the user choice.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
long int bin_to_decimal(long int);
void dec_to_bin(long int);
int main()
{
long int bnum[5];
int dnum[5], sum = 0, limit, i;
cout<<"How many numbers you want to add = ";
cin>>limit;
cout<<"Enter "<<limit<<" numbers = ";
for(i = 1; i <= limit; i++)
{
cin>>bnum[i];
dnum[i] = bin_to_decimal(bnum[i]);
sum = sum + dnum[i];
} //end of for loop
//call function to convert the result into binary
dec_to_bin(sum);
getch();
return 0;
}
//conver binary number to decimal
long int bin_to_decimal(long int num)
```