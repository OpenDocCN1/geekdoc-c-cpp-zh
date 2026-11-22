

/*PROG 10.16 DEMO OF VIRTUAL FUNCTION VER 5 */
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout<<"Hello from show of first class"<< endl;
}
};
class second : public first
{
public :
void show( )
{
cout<<"Hello from show of second class"<< endl;
}
};
class third : public first
{
public :
void show( )
{
cout<<"Hello from show of second class"<< endl;
}
void fun( )
{
cout<<"Hello from fun of third class"<< endl;
}
};
void main( )
{
clrscr( );
first *ptr;
first f;
second s;
third t;
ptr = &f;
ptr->show();
ptr->fun(); //line 1
ptr = &s;
ptr->show();
ptr->fun(); //line 2
ptr = &t;
ptr->show();
ptr->fun(); //line 3
getch();
}
```

OUTPUT :
ERROR IN THE PROGRAM

EXPLANATION : The function fun is not present in the first class. So the line 1, 2 and 3 causes error in the program.

/**PROG 10.17 DEMO OF VIRTUAL FUNCTION VER 6*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
void show()
{
cout<<"Hello from show of first class"<<endl;
}
};
class second : public first
{
public :
virtual void show()
{
cout<<"Hello from show of second class"<<endl;
}
};
class third :public second
{
public :
void show()
{
    cout << "Hello from show of third class" << endl;
}
};

void main()
{
    clrscr();
    first *fptr;
    first f;
    second s, *sptr;
    third t;
    fptr = &f;
    fptr->show();
    fptr = &s;
    fptr->show();
    sptr = &s;
    sptr->show();
    sptr = &t;
    sptr->show();
    getch();
}
```

OUTPUT :

Hello from show of first class
Hello from show of first class
Hello from show of second class
Hello from show of third class

EXPLANATION :

The function show is not virtual in the class first and first is the base class for class second. So the statement
fptr = &s;
fptr->show ();
Executes show of class first will be called. The class second is the base class for class third. In class second show is virtual and this show in class third is overriden. In the statement
sptr = &s;
sptr->show ();
sptr contains the address of second class object so function show of class second is called. In the following statements as :
sptr = &t;
sptr->show ();
sptr contains the address of object of class third. As show is virtual in the class second so function of class third will be called.

## 10.6 RULES FOR VIRTUAL FUNCTION

There are some rules for using virtual functions. You must keep these rules in your mind when you are dealing with virtual functions failing which compiler may flash errors. The rules are :

- 1. They cannot be declared outside the class *i.e.*, must be member of some class.
- 2. They can be called using object pointers and even using objects but actual works can be seen only with pointers.
- 3. They cannot be declared as static.
- 4. Virtual constructor is not possible but we can have virtual destructor.
- 5. A virtual function can be friend to another class.
- 6. Making a virtual function in base class is simply a choice for the derived class. The derived class may or may not override virtual function of the base class.
- 7. In the absence of virtual keyword, the function to be invoked is determined by the type of pointer. The compiler does not check what type of object is stored in the pointer.
- 8. When virtual keyword is present, functions are called on the basis of which type of object pointer hold in it.
- 9. Never use ++ or -- operator on pointer of base class pointer to get the next object of derived class. It will only forward/backward the pointer relative to its own class type.
- 10. Pointers follow the hierarchy of inheritance and pay regards to the older. That is, we can store in a pointer of base class address of any derived class object, but in a pointer of derived class we cannot store object of first class.

## 10.7 PURE VIRTUAL FUNCTION AND ABSTRACT CLASS

A pure virtual function is a function which has its body set to 0 *i.e.*, the pure virtual function does not have any body. A function declared in a way as shown :

```
virtual void set ( ) =0;
```

It is known as pure virtual function. Here = 0 does not mean that function show is equal to 0. It simply means that the virtual function show has no body. The pure virtual function act as an interface and any class which inherits the class in which pure virtual function is present, has to provide the implementation for the function show.

Any class which contains at least a pure virtual function is termed as an abstract class. An abstract class is a class whose objects cannot be created. As its objects cannot be created, this class has to be inherited by some other class. The derived class must define the implementation of all the pure virtual function presents in the class. If the derived class does not define all the pure virtual function than derived class also becomes abstract class. It is not necessary that all functions in an abstract class must be pure virtual. An abstract class may have other virtual or non-virtual functions, data members which may be used by the objects of derived classes. As said earlier objects of an abstract class cannot be created but pointers and references of an abstract class can be created.

The concept behind abstract class is to force derived classes to redefine pure virtual functions as per their requirements and features they posses.

/*PROG 10.18 DEMO OF PURE VIRTUAL FUNCTION VER 1*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
    void virtual show()=0;
};
class second : public first
{
public :
    void show( )
    {
        cout << "show of second class" << endl;
    }
};
void main( )
{
    first *ptr=new second;
    ptr->show( );
    getch( );
}
OUTPUT :
show of second class
```

EXPLANATION : The declaration `void virtual show()=0;` tells the compiler that **show** is a **pure virtual function** as function show has no body. In other way body is equal to **0**. This makes class first as **abstract class** whose objects cannot be created but pointer & references can be. Any class which inherits an abstract class has to provide the definition of function show. The class **second** inherits class first and provide the definition for show. In the main we create a pointer of first and in it assign the address of dynamically created object of second class. Later we call function show. Show of class **second** will be called.

/*PROG 10.19 DEMO OF PURE VIRTUAL FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
    void virtual show() =0;
};
class second :public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
};
class third :public first
{
};
void main( )
{
first *ptr=new second;
ptr->show( );
ptr=new third; // line causes error
ptr->show( );
}
```

OUTPUT :
ERROR MESSAGE
Cannot create instance of abstract class 'third'

EXPLANATION : The class first has one pure virtual function show, so class first becomes abstract class. The class second inherits class first and provides implementation of function show. The class third also inherits function first but does not provide implementation of show, so class third becomes abstract class. In the main we are trying to create object of third class which is an abstract class. This causes error as we cannot create object of an abstract class.

/*PROG 10.20 DEMO OF PURE VIRTUAL FUNCTION VER 3*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
void virtual show() =0;
};
class second :public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
};
class third :public first
{
public :
void show( )
{
cout << "Show of third" << endl;
}
};
void main( )
{
clrscr( );
second s;
third t;
int i;
first *ptr[]={&s,&t};
for(i=0;i<2;i++ )
ptr[i]->show( );
getch( );
}
```

OUTPUT :
Show of second
Show of third

**EXPLANATION :** Both class second and class third provides the implementation for pure virtual function show. In the main we create an object of class second s and an object of class third t. We create an array of pointers of class first type and in it store the addresses of object s and object t. As class first is the base class for both classes second and class third, we can do the following operation :
first *ptr [] = { &s, &t};
In the for loop when i=0 we have the expression ptr[0]->show as ptr[0] contains the address of second class object so show of second class is called. When i=1 we have the expression ptr[1] ->show as ptr[1] contains the address of third class object so show of third class is called.

