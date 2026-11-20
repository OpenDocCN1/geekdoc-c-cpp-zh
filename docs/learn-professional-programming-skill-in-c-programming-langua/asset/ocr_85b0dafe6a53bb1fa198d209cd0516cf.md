```
```c
cin>>ip;
dec_to_hexa(ip);
getch();
return 0;
}
void dec_to_hexa(char ip[])
{
int c = 0, r,
long int num;
num = atol(ip); //Convert string ip into long value
while(num > 0)
{
r = num % 16;
num = num / 16;
if(r == 0) ip[c] = '0';
else
if(r == 1) ip[c] = '1';
else
if(r == 2) ip[c] = '2';
else
if(r == 3) ip[c] = '3';
else
if(r == 4) ip[c] = '4';
else
if(r == 5) ip[c] = '5';
else
if(r == 6) ip[c] = '6';
else
if(r == 7) ip[c] = '7';
else
if(r == 8) ip[c] = '8';
else
if(r == 9) ip[c] = '9';
else
if(r == 10) ip[c] = 'A';
else
if(r == 11) ip[c] = 'B';
else
```
```