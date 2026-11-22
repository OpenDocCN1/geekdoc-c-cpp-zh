```
private:
int feet;
float inches; public:
distance()
{
feet = inches = 0;
}
distance(int f,float i)
{
feet=f; inches=i;
}
void read()
{
cout<<"\nEnter Distance (Feet Inches)\n"; cin>>feet>>inches;
}
void print()
{
cout<<"\nThe Distance is "<<feet<<"' "<<inches<<"\"\n";
}
operator float()
{
float i;
i = feet * 12 + inches; return i;
};
void main()
{
float in;
distance d1;
d1.read();
in = d1; // in = float(d1);
d1.print();
cout<<"\nTotal Inches : "<<in<<"\""; }
```

# 4. Program to understand the concepts of class to class conversion

```
#include <iostream.h> class dm
{
private:
float m; public:
dm() {
m = 0;
}
dm(float v) {
m = v;
}
}
```