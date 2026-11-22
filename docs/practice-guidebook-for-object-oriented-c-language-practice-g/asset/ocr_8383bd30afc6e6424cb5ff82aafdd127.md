```
cout<<"\nC1 object is equal to C2";
else
cout<<"\nC1 object is not equal to C2"; }
```

# 5. Program to understand the concepts of unary operator overloading using friend function

```
#include <iostream.h> class distance
{
private:
int feet;
float inches;
public:
distance(int f=0,float i=0.0) {
feet = f; inches = i; }
void read()
{
cout<<"\nEnter Distance (Feet Inches)\n"; cin>>feet>>inches;
}
void print()
{
cout<<"\nThe Distance is "<<feet<<" "<<inches<<"\n";
}
friend distance operator ++(distance&);
friend distance operator -(distance);
};
distance operator ++(distance &d)
{
d.feet++;
d.inches++;
return d;
}
distance operator -(distance d) {
return distance(-d.feet,-d.inches); }
void main()
{
distance d1,d2;
d1.read();
d2 = ++d1;
d1.print();
d2.print();
d1 = -d2;
d1.print();
d2.print();
}
```

# 6. Program to understand the concepts of binary operator overloading using friend function