```
side_a = a; side_b = b;
}
virtual double Area () // define Area method of Rectangle class
{ return side_a * side_b; }
private:
double side_a;
double side_b;
};
class Circle : public Figure {
public:
Circle ()
{ radius = 0; }
virtual void getUserInputs () // Circle requires one input
double r;
cout << "Enter radius followed by <Enter>" << endl;
cin >> r;
if (cin.eof ())
{ cout << "Program terminating" << endl;
exit (0);
}
if (!cin.good ()) || (r > 0))
{ cout << "Invalid input. Program terminating" << endl;
exit (0);
}
radius = r;
}
virtual double Area () // define Area method of Circle class
{ return radius * radius * 3.14; }
private:
double radius;
};
class Triangle : public Figure {
public:
Triangle ()
{ x = y = z = a = 0; }
virtual void getUserInputs () // Triangle requires three inputs
cout << "Enter the three sides of your triangle and hit <Enter> "
<< endl;
cin >> x >> y >> z;
if (cin.eof ())
{ cout << "Program terminating" << endl;
exit (0);
}
if (!cin.good ())
```