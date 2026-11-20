The only way one constructor can call another in a given class is through the member initializing list. You cannot call a `cbox` constructor to assist with creating an object in the body of a `cbox` constructor. Calling a constructor in the body of a constructor, or any function for that matter, is creating an independent object.

# PRIVATE MEMBERS OF A CLASS

Having a constructor that sets the values of the data members of a class object but still allows any part of a program to mess with what are essentially the guts of the object, is almost a contradiction in terms. To draw an analogy, after you have arranged for a brilliant surgeon with skills honed over years of training to do things to your insides with a sharp knife, letting the local plumber or brick-layer have a go is a bit risky, to say the least. You need protection for your class data members.

You can get the security you need by using the `private` keyword when you define the class members. Data and function members of a class that are `private` can, in general, be accessed only by member functions of a class. There's one exception, but we'll worry about that later. A normal function has no direct means of accessing the `private` members of a class. This is shown in Figure 7-6.

![](bbox=[0.15, 0.45, 0.65, 0.8])

FIGURE 7-6

Having the possibility of specifying some class members as `private` enables you to separate the *interface* to the class from its internal implementation. The interface to a class consists of the `public` data members and the `public` member functions. Where necessary, public member functions can