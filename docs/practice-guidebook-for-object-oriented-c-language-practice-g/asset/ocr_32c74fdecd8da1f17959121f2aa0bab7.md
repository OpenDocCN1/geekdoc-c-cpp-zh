```
public:
virtual void calculate()=0; //pure virtual void read()
{
cout<<“Enter Radius = “, cin>>rad;
}
void print()
{
cout<<”\n nRadius = “<<rad; cout<<”\n Result = “<<ans;
};
class area : public circle
{
public:
void calculate()
{
ans=3.14*rad*rad;
};
class circum : public circle {
public:
void calculate()
{
ans=2*3.14*rad;
}
void main()
{
circle *cp;
// circle c1; abstract class area a1;
circum c1;
int choice;
do
{
cout<<”\n\n1. Calculate Circle Area”; cout<<”\n2. Calculate Circle Circumference”;
cout<<”\n\n3. Exit”;
cout<<”\n\nEnter Choice : “;
cin>>choice;
if(choice==1)
cp = &a1;
else if(choice==2)
cp = &c1;
else if(choice==3)
break;
else
{
cout<<”\n\nInvalid Choice”; continue;
}
}
```