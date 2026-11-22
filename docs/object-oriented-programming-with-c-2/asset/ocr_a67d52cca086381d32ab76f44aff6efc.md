# Explanation

In Program 13.9, m is declared to be an array of measure type of size 10. The array m can thus accommodate 10 measurements. The int type variables n and i are to collect the number of measurements to deal with [1–10] and to traverse the objects in the array respectively. The purpose of the program is to find the sum of n measurements, which is collected by the object s.

After accepting the number of measurements into the variable n, they are accepted with the segment:

```
for(i = 0; i < n; i++)
	m[i].get();
```

The following segment accomplishes the process of finding the sum:

```
s = a[0];
for(i = 1; i < n; i++)
	s.sum(a[i]);
```

Note that the object s is assigned the object m[0], the first measurement in the list. The member function sum() is called with the object s by passing the remaining objects in the array m. Once the loop completes, the object s would collect the sum of all the n measurements in the array and it is displayed.

# 13.6 Arrays as Members of Classes

So far we considered scalar types of data as members of classes. Similar to the way we use arrays within the structures, we can use arrays as member data of class types as well. We will examine this in the following programs.

# Program 13.10 To Illustrate Arrays as Members of Classes

```
#include <iostream.h>
class vector
{
	private:
		int a[5];
	public:
		void get();
		void display();
};
void vector :: get()
{
	int i;
	for(i = 0; i < 5; i++)
		cin >> a[i];
}
void vector :: display()
```