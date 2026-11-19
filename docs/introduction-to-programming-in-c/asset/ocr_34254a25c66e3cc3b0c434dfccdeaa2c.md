The definitions of the three classes are given below.

```
class X {
protected:
	double x;
public:
	X() { x = 0; }
	void updateX(double a) { x = a; }
	double retrieveX() { return x; }
};
```

```
class Y : public X {
protected:
	double y;
public:
	Y() { y = 0; }
	void updateY(double a) { y = a; }
	double retrieveY() { return y; }
};
```

```
class Z : public Y {
private:
	double z;
public:
	Z() { z = 0; }
	void updateZ(double a) { z = a; }
	double retrieveZ() { return z; }
};
```

There is no syntax that carries the Inheritance directly from class Z to class X. However, the use of the : public syntax through the two levels of the classes Z and Y serves to focus the double-level Inheritance of the Z class in the X class. Thus, if the following instantiation of a Z object named a occurs as shown below,

```
Z a;
```

the object a is understood to be a point in three-dimensional (x, y, z) space, having the coordinates (0, 0, 0). Likewise, the instantiation of the Y object b as shown below

```
Y b;
```