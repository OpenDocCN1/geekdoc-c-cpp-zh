Notice the statement that calls the static function mainOffice:

```
Budget::mainOffice(amount);
```

Calls to static member functions are normally made by connecting the function name to the class name with the scope resolution operator. If objects of the class have been defined, static member functions can also be called by connecting their names to the object with the dot operator. Thus the last output statement of Program 11-3 could be written as

```
cout << divisions[0].getCorpBudget() << endl;
```

The this pointer cannot be used in a static member function, because static member functions are not called through any instance of their class. Moreover, a static member function cannot access an instance member of its class unless it specifies what instance the member belongs to. For example, in the class

```
class StatAccess
{
   private:
   int x;
   public:
   static void output()
   {
   cout << x; // Incorrect access of non-static member
   }
StatAccess(int x) { this->x = x; }
};
```

The attempt to access x in the statement cout << x is incorrect because it is tantamount to an implicit use of the this pointer, which the static function output does not have. In contrast, in the following modified example of the same class, the static member function print correctly accesses the nonstatic member x because it qualifies it with the name of a class object passed to it as a parameter.

```
class StatAccess
{
   private:
   int x;
   public:
   static void print(StatAccess a)
   {
   cout << a.x;
   }
StatAccess(int x) { this->x = x; }
};
```

An advantage of static member functions is they can be called before any instances of the class have been created. This allows them to be used to perform complex initialization tasks that have to be done before objects of the class have been created.