of the dependence of the **Dependent** class upon the **Base** class. In addition, the **protected** qualifier stands over the data members of the **Base** class to specify that objects of a **Dependent** class have immediate access to the data members of their **Base** class. However, no other program code has immediate access to these data members. The usage of this syntax is shown below for the definitions of the **Flatware** class and its three dependent classes, including prototype definitions of their methods.

```
class Flatware {
protected: // Base class data members are designated as protected
    double length;
    char* material;
public:
    Flatware () // Default Constructor
    { length = 0;
      material = new char [1];
      *material = '\0'; }
    ~Flatware () // Destructor
    { delete [] material; }
    void updateLength (double);
    double retrieveLength ();
    bool updateMaterial (char*);
    char* retrieveMaterial ();
};
```

```
class Knife : public Flatware // Designate public access to Base class data
// members and methods
{
private: // Dependent class data members designated as private
    char* bladeType;
public:
    Knife ()
    { bladeType = new char [1];
      *bladeType = '\0'; }
    ~Knife () // Destructor
    { delete [] bladeType; }
    void updateBladeType (char*);
    char* retrieveBladeType ();
};
```