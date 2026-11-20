Replace the comments in the code with the CMessage class and destructor definitions from the previous section; it won't compile without this (the source code in the download contains all the code for the example).

# How It Works

At the beginning of main(), you define an initialized CMessage object, motto, in the usual manner. In the second declaration, you define a pointer to a CMessage object, pm, and allocate memory for the CMessage object that is pointed to by using operator new. The call to new invokes the CMessage class constructor, which has the effect of calling new again to allocate space for the message text pointed to by the data member m_pMessage. If you build and execute this example, it will produce the following output:

```
A miss is as good as a mile.
A cat can look at a queen.
Destructor called.
Destructor called.
```

You have two destructor calls recorded in the output, one for each of the two CMessage objects. I said earlier that the compiler doesn't take responsibility for objects created in the free store. The compiler arranged to call your destructor for the object motto because this is a normal, automatic object, even though the memory for the data member was allocated in the free store by the constructor. The object pointed to by pm is different. You allocated memory for the object in the free store, so you have to use delete to remove it. Try commenting out the statement that appears just before the return statement in main():

```
// delete pm; // Manually delete object created with new
```

If you run the code now, it will produce this output:

```
A miss is as good as a mile.
A cat can look at a queen.
Destructor called.
```

Now you get just one call of your destructor. This is surprising in a way. Clearly, delete is only dealing with the memory allocated by the call to new in the function main(). It only freed the memory pointed to by pm. Because your pointer pm points to a CMessage object (for which a destructor has been defined), delete also calls your destructor to allow you to release the memory for the members of the object. So when you use delete for an object created dynamically, it will always call the destructor for the object before releasing the memory that the object occupies. This ensures that any memory allocated dynamically for class members will also be freed.

# IMPLEMENTING A COPY CONSTRUCTOR

When you allocate space for class members dynamically, there are demons lurking in the free store. For the CMessage class, the default copy constructor is woefully inadequate. Suppose you write these statements:

```
CMessage motto1 {"Radiation fades your genes."};
CMessage motto2 {motto1}; // Calls the default copy constructor
```