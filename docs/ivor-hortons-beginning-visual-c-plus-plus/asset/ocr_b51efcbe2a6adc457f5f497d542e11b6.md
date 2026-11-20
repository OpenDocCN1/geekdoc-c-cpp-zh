```
class CBox
{
public:
static int objectCount;
...
private:
double m_Length;
double m_Width;
double m_Height;
...
```

![](bbox=[0.09, 0.34, 0.64, 0.56])

# FIGURE 7-7

One use for a static data member is to count how many objects actually exist. You could add a static data member to the public section of the CBox class by adding the following statement to the previous class definition:

```
static int objectCount; // Count of objects in existence
```

You now have a problem. How do you initialize the static data member? You can't initialize the static data member in the class definition — that's simply a blueprint for an object, and initializing values are not allowed. You don't want to initialize it in a constructor, because you want to increment it every time the constructor is called so the count of the number of objects created is accumulated. You can't initialize it in another member function because a member function is associated with an object, and you want it initialized before any object is created. The answer is to write the initialization of the static data member outside of the class definition with this statement:

```
int CBox::objectCount(0); // Initialize static member of class CBox
```