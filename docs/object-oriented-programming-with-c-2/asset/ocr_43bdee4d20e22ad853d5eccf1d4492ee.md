```
class B : public A
{

};
```

# ## 16.2 Single Level Inheritance

If only two classes are involved in the derivation then it is called -.
The following programs illustrate single level inheritance.

# ### Program 16.1 To Illustrate Inheritance

```
#include <iostream.h>
class integer
{
	protected:
	int x;
	public:
	void get();
	void display();
	void increment();
};
void integer :: get()
{
	cin >> x;
}
void integer :: display()
{
	cout << x << "\n";
}
void integer :: increment()
{
	x++;
}
class d_integer : public integer
{
	public:
	void decrement();
};
void d_integer :: decrement()
```