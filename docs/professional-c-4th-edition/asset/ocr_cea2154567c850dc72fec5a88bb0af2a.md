The protected version of talk() in the Shy class properly overrides the Gregarious::talk() method. Any client code that attempts to call talk() on a Shy object gets a compilation error:

```
Shy myShy;
myShy.talk(); // Error! Attempt to access protected method.
```

However, the method is not fully protected. One only has to obtain a Gregarious reference or pointer to access the method that you thought was protected:

```
Shy myShy;
Gregarious& ref = myShy;
ref.talk();
```

The output of this code is as follows:

```
Shy reluctantly says hello.
```

This proves that making the method protected in the derived class actually override the method (because the derived class version is correctly called), but it also proves that the protected access can't be fully enforced if the base class makes it public.

> NOTE There is no reasonable way (or good reason) to restrict access to a public base class method.

> NOTE The previous example redefined the method in the derived class because it wants to display a different message. If you don't want to change the implementation, but instead only want to change the access level of a method, the preferred way is to simply add a using statement in the derived class definition with the desired access level.

It is much easier (and makes more sense) to lessen access restrictions in derived classes. The simplest way is to provide a public method that calls a protected method from the base class, as shown here:

```
class Secret
{
 protected:
 virtual void dontTell() { cout << "I'll never tell." << endl; }
};
```

```
class Blabber : public Secret
{
 public:
 virtual void tell() { dontTell(); }
};
```

A client calling the public tell() method of a Blabber object effectively accesses the protected method of the Secret class. Of course, this doesn't really change the access level of dontTell(), it just provides a public way of accessing it.