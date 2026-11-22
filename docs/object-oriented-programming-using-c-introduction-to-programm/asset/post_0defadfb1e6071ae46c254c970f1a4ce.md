
client's holdings in each of the four investment types. If any investment type's value is more than 40% of the client's total holdings, an appropriate message displays warning that the client's portfolio might be out of balance. Also create a display function for the Portfolio class to display all the details. Add any additional functions you need to the classes.

Write a main() function that continues to prompt a user for Portfolio data until a negative value is entered for the client account number. Create each Portfolio object and display its values, including the possible out-of-balance warning message.

Save the file as Portfolio.cpp.

## UP FOR DISCUSSION

- 1. In many of the end-of-chapter exercises in this book, you have created extremely simple games that rely on random-number generation. However, most computer games are far more complex. If you are not familiar with them, find descriptions of the games Grand Theft Auto and Stubbs the Zombie. Why are some people opposed to these games? Do you approve of playing them? Would you impose any age restrictions on players?

- 2. What are the advantages of declaring named constants in your classes and programs? Can you think of any disadvantages?

## UNDERSTANDING FRIENDS AND OVERLOADING OPERATORS

- In this chapter, you will:
  - Learn what a friend is
  - Declare a friend function
  - Examine the benefits of polymorphism and overloading
  - Use a friend function to access data from two classes
  - Learn the general rules that apply to operator overloading
  - Overload an arithmetic operator
  - Overload operators to work with an object and a primitive type
  - Chain multiple mathematical operations in an expression
  - Overload the insertion operator (<<) for output
  - Overload the extraction operator (>>) for input
  - Overload the prefix and postfix ++ and -- operators
  - Overload the == operator
  - Overload the = operator
  - Overload the subscript and parenthesis operators

Creating classes that contain private data and public interfaces to the data is a hallmark of object-oriented programming, in part because the technique allows objects to resemble their real-world counterparts. However, you occasionally may want to allow some outside functions to have access to private data so that you can add “natural” language features to your objects, such as arithmetic operators and insertion and extraction operators. This chapter expands your mastery of object-oriented programming in C++ by familiarizing you with friend functions and overloaded operator functions. These features allow you to create classes that clients can use in an intuitive manner.

## WHAT ARE FRIENDS?

Encapsulation and data hiding are two primary features of object-oriented programs. You use encapsulation when you place data and functions together in a capsule as objects. You use data hiding when you create private class members; they remain inaccessible to functions that are not part of the class. In the classes you have written, you took advantage of data hiding: Once you create a class, including writing and debugging all of its member functions, no outside function could ever modify or use the private data in your class. Only the functions that are part of a class can access the class’s private data. This approach ensures that all data members are used correctly and appropriately.

Sometimes, however, it is convenient to allow an outside, nonmember function to have access to a private data member. For example, you might have two objects that belong to different classes, and you want a single function to use data members from each object. If the function is a member of the first class, it doesn’t have access to the data in the second class; if the function is a member of the second class, it doesn’t have access to the data in the first. One solution to this dilemma is to create special functions called friend functions.

A friend function is a function that can access the non-public members of a class, even though the function itself is not a member of the class. A friend function is a normal function with special access privileges.

In addition to friend functions, you can create friend classes. A friend class is a class in which every function can access non-public members of another class; in other words, every function in a friend class is a friend function.

In your own relationships, when you bestow friendship on someone, you often give your friend access to private information that you don’t want the outside world to know. For example, you might give a friend a key to your house, tell a friend your salary, or provide your friend with embarrassing details of your high school days. In a similar way, a C++ function or class that is a friend has access to the private information in a class.

Non-public members of a class include all private and protected data fields and functions. You will learn about the protected access specifier in Chapter 10.

A friend function can access private data from a class of which it is not a member, but a friend function cannot be a friend on its own. That is, when you create a function, you cannot

## CHAPTER NINE

simply call it a friend function and declare it to be the friend of a class, thus allowing access to the private data in the class. Instead, when you create a class, you must declare the names of the functions you will allow to be friends of your class. You must specifically name all functions that will have access to a class’s private data.

The C++ friend relationship is always one-sided. A class declaration must state which functions will be its friends; functions cannot declare that they are friends of a class. You can think of a class as bestowing friendship on or granting friendship to a function. When you think about the principles of data hiding and encapsulation, this idea makes sense. You use data hiding to make data members in a class private so that you can control access to them. Making data members private would serve no purpose if any function could declare itself to be a friend of your class and then alter the private data within your class’s objects. When creating a class, you must consciously decide whether any outside functions will have access to your private data, and you must explicitly bestow friendship on those functions.

Because friend functions can access private data, and the data members are private for a reason, friend functions should be used only when absolutely necessary. Use friend functions only when it makes sense that a nonmember function should be able to use a private piece of data. Don’t write friend functions simply to overcome data encapsulation—that approach violates the spirit of object-oriented programming. Instead, most of the time, you should provide access to private data using public functions that return data values.

Some programmers disapprove of the use of friend functions because they weaken the object-oriented concept of hiding data. However, others think of friend functions the same way they think of any public functions—as interfaces to the class. On a few occasions, being able to grant friend status to a function is helpful. Later in this chapter, you will learn about overloading operators, in which friendship plays a useful part.

Some programmers would go as far as to say that friend functions are an object-oriented perspective, the use of friend functions is overloading operators.

## TWO TRUTHS AND A LIE: WHAT ARE FRIENDS?

- 1. A friend function is a function that can access the non-public members of a class, even though the function itself is not a member of the class.
- 2. When you write a function that will become the friend of a class, you use the keyword friend in the function heading.
- 3. Most of the time, you should provide access to private data using public functions that return data values.

## HOW TO DECLARE A FUNCTION AS A FRIEND

Figure 9-6 shows a class named Customer that can be used by a business to hold a customer number and the balance owed. The class contains three functions; two are members of the class. The default constructor for the Customer class supplies values for the data fields if none are provided when a Customer object is instantiated. The displayCustomer()
