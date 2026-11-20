```
cout<<"Enter any integer value either positive or negative = ";
cin>>x;

try
{
if(x == 0)
throw '*'; //call the character argument catch block
else
if(x > 0)
throw 1; //call the integer argument catch block
else
if(x < 0)
throw 0.1; //call the float argument catch block
}
catch(char)
{
cout<<"The character argument catch block";
}
catch(int)
{
cout<<"The Integer argument catch block";
}
catch(double)
{
cout<<"The Float argument catch block";
}
getch();
return 0;
}
```