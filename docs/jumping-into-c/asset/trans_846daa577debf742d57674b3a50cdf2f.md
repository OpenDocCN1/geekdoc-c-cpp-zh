

```
LinkedList list_one;
LinkedList list_two( list_one );
```

这只是使用构造函数的一种特殊情况——一个接受与正在构造的对象相同类型的对象的构造函数。这个构造函数称为拷贝构造函数。拷贝构造函数应该使新对象成为原对象的直接副本。在这里，list_two 应该被初始化，使其看起来与 list_one 完全一样。这有点像赋值运算符，区别在于你不是拥有一个现有的类，而是从一个完全未初始化的类开始。这是一件好事，因为这意味着你不需要浪费任何 CPU 时间来构造类，只是为了覆盖值。拷贝构造函数通常相当容易实现，并且通常看起来很像赋值运算符。

Here's what it would look like for LinkedList:

```
class LinkedList
{
public:
    LinkedList (); // constructor
    ~LinkedList (); // destructor, notice the tilde
    LinkedList& operator= (const LinkedList& other);
    LinkedList (const LinkedList& other);

    void insert (int val); // adds a node

private:
    LinkedListNode * _p_head;
};
```

```
LinkedList::LinkedList (const LinkedList& other)
    : _p_head( NULL ) // start off with NULL in case the other list is
empty
{
    // Notice that this code is quite similar to operator=
    // It would make sense to create a helper method that
    // does this work in a real program
    LinkedListNode * p_itr = other._p_head;
    while ( p_itr != NULL )
    {
        insert ( p_itr->val );
    }
}
```

See, easy as pie.

The compiler will provide you a default copy constructor if you don't write your own. This copy constructor behaves like the default assignment operator: it runs the copy constructor for each object of the class, and it does a regular copy for values like integers and pointers. In most cases, if you needed to create an assignment operator, you probably also need to include a copy constructor.

There's one thing you should know about the copy constructor that sometimes surprises beginners--it sure surprised me the first time I saw it. If you write this code:

```
LinkedList list_one;
LinkedList list_two = list_one;
```

What do you think will happen—will it call the assignment operator? Nope, turns out that the compiler is smart enough to recognize that list_two is being initialized based on list_one, and it will actually call the copy constructor for you, saving some extraneous object initialization. Isn't that nice?

## The full list of compiler generated methods

You've now seen every method that the compiler will automatically generate for you:

- 1) Default constructor
- 2) Default destructor
- 3) Assignment operator
- 4) Copy constructor

For every class you create, you should consider whether you can accept the compiler's default implementations for these methods or not. Many times, you can, but when you are working with pointers, you will often want to declare your own destructor, assignment operator and copy constructor. (Generally, if you need one, you need them all.)

## Preventing copying entirely

Sometimes you just don't need to be able to copy objects at all. Wouldn't it be nice to say, “don’t allow this object to be copied”? Doing so would let you avoid implementing the copy constructor or assignment operator and there'd be no risk of the compiler generating dangerous versions of these methods.

There are also situations where it is simply wrong for an object to be copyable. For example, if you have a computer game with a class representing the current user's spaceship, you don't really want to have copies of that spaceship—you only want a single spaceship that contains all the information about the current user.

You can prevent copying by declaring the copy constructor and assignment operator but never implementing them. Once you've declared the method, the compiler won't auto-generate it for you anymore. If you try to use it, you'll get an error at link time because you used an undefined function. This can be a little bit confusing, because the linker won't tell you the exact line of code that has the problem. You can get much better error messages by making the methods private as well; this way, the error will occur at the compiler stage in most cases, giving easier-to-understand error messages. Let's see how to do that:

```
class Player
{
public:
    Player ();
    ~Player ();

private:
    // prohibited, by declaring but not defining these methods, the
    // compiler will not generate them for us
    operator= (const Player& other);
    Player (const Player& other);
    PlayerInformation *_p_player_info;
};
// No implementation of the assignment operator or copy constructor
```

In summary, you should almost always choose one of the following options:

- 1) Use both the default copy constructor and assignment operator
- 2) Create both your own copy constructor and assignment operator
- 3) Make both the copy constructor and assignment operator private, without any implementation

If you do nothing, you will get option 1 thanks to the compiler. It's often easiest to start with option 3, and later add the assignment operator and copy constructor if you find a need for them.

## Quiz yourself

- 1. When do you need to write a constructor for a class?
  - A. Always, without the constructor you can't use the class
  - B. Whenever you need to initialize the class with non-default values
  - C. Never, the compiler will provide a constructor for you all the time
  - D. Only if you need to have a destructor too

- 2. What is the relationship between the destructor and the assignment operator?
  - A. There isn't any
  - B. Your class's destructor is called before running the assignment operator
  - C. The assignment operator needs to specify what memory should be deleted by the destructor
  - D. The assignment operator must make sure that it is safe to run both the destructors of the copied class and the new class

- 3. When do you need to use an initialization list?
  - A. When you want to make your constructors as efficient as possible and avoid constructing empty objects
  - B. When you are initializing a constant value
  - C. When you want to run the non-default constructor of a field of the class
  - D. All of the above

- 4. What function is run on the second line of this code?
```
string str1;
string str2 = str1;
```
  - A. The constructor for str2, assignment operator for str1
  - B. The constructor for str2, assignment operator for str2
  - C. The copy constructor for str2
  - D. The assignment operator for str2

- 5. Which functions are called in this code, and in what order?

```
{
 string str1;
 string str2;
 }
```

  - A. The constructor for str1, the constructor for str2
  - B. The destructor for str1, the constructor for str2
  - C. The constructor for str1, the constructor for str2, the destructor for str1, the destructor for str2
  - D. The constructor for str1, the constructor for str2, the destructor for str2, the destructor for str1

- 6. If you know a class has a non-default copy constructor, what should be true about its assignment operator?
  - A. It should have a default assignment operator
  - B. It should have a non-default assignment operator
  - C. It should have a declared, but not implemented, assignment operator
  - D. Either B or C is valid

(View solution on page 373)

## Practice problems

- 1. Implement a vector replacement that operates only on integers, vectorOfInt (you don't need to use templates like the normal STL). Your class should have the following interface:
  - A no-argument constructor that allocates a 32 element vector
  - A constructor that takes an initial size as the argument
  - A method get, taking an index as returning the value at that index
  - A method set, that takes an index and a value, and sets the value at that index
  - A method pushback that adds an element to the end of the array, resizing if necessary
  - A method pushfront that adds an element to the beginning of the array
  - A Copy constructor and assignment operator

Your class should not leak memory; any memory it allocates must be deleted. Try to think carefully about how your class can be misused, and how you should handle them. What do you do if a user gives a negative initial size? What about accessing a negative index?

