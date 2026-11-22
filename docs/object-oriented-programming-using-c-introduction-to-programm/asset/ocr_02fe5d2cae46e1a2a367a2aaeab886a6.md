![](bbox=[0.183, 0.103, 0.603, 0.233])

Figure 8-2 Output of program in Figure 8-1

Instead of using the automatically supplied constructor when you instantiate an object, you can write your own default version. You write your own constructors for classes any time you want specific tasks performed when an object is instantiated. Although you can write virtually any C++ statement in a constructor, most often you write a constructor because you want to properly define or initialize all data members in an object when it is created.

> Each class can have at most one default constructor.

> The automatically supplied constructor that executes when you do not explicitly write a constructor is a default constructor. (In other words, it takes no parameters.) Programmers sometimes erroneously refer to the automatically supplied constructor as the default constructor. (In other words, they omit the word automatically.) Actually, any constructor that requires no arguments is a default constructor, so if you write a constructor that does not require any arguments, it is a default constructor. The automatically supplied constructor is simply an example of a default constructor.

Constructors differ from other member functions in two ways:

+   - You must give a constructor the same name as the class for which it is a constructor.
+   - You cannot give a constructor a return type (it's not necessary because constructors always return an object of the class to which they belong).

A constructor must have the same name as its class because the constructor is called automatically when an object is created. If you tried to name a constructor something other than its class name, C++ would not know it was a constructor. In other words, without the same name as the class, C++ would not know the constructor was the correct function to call when an object was created.

Constructors are not coded with a return type. This format doesn't mean the return type is void. Because it is not a type, you should not use the term void when you code a constructor; constructors are always written without a return type.

Consider the Employee class in Figure 8-3. The Employee is similar to the version in Figure 8-1, but a shaded prototype for a constructor has been added. You can place the constructor prototype at any position within the list of public class members; many programmers place it first because it is the first function used by the class.