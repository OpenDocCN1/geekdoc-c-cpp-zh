The management personnel of a pet store might want to create several derived classes from PetStoreItem. For example, a specialized class would be appropriate for animals that are for sale in the store; other specialized classes might support food items, pet accessories, books, training classes, and so on. You can create a derived PetStoreAnimal class that contains all members of PetStoreItem, plus a data field for the age of the pet and its own constructor. Figure 10-21 shows the class definition for PetStoreAnimal.

```
class PetStoreAnimal: public PetStoreItem
{
 protected:
 int petAge;
 public:
 PetStoreAnimal(int);
 };
```

Figure 10-21 The PetStoreAnimal class with incomplete constructor

If the PetStoreAnimal class were merely a noninheriting or base class, its constructor could have the following implementation:

```
PetStoreAnimal : PetStoreAnimal(int age)
{
 petAge = age;
 }
```

> DON'T DO IT
> This constructor won't work because the parent class constructor requires arguments.

If PetStoreAnimal were a simple base class, the PetStoreAnimal class constructor could require just an integer argument that would be assigned to the petAge field. However, because PetStoreAnimal is derived from PetStoreItem, when a child class object is instantiated, a PetStoreItem object is constructed first, and the PetStoreAnimal class constructor is called. The PetStoreItem constructor requires arguments for stockNum and price, so those arguments have to be provided to the constructor.

The PetStoreAnimal class constructor must provide values for all the arguments it needs as well as all the arguments its parent needs. In other words, the PetStoreAnimal class needs values for the stock number and price so that PetStoreItem can be constructed. The values can be constant or variable. For example, one possible PetStoreAnimal constructor implementation might be the following:

```
PetStoreAnimal : PetStoreAnimal(int age) : PetStoreItem(1234, 69.95)
{
 petAge = age;
 }
```

In this example, two constant values—1234 and 6995—are provided for the parent constructor. Another possibility is to revise the PetStoreAnimal constructor prototype so it accepts three arguments, as follows:

```
PetStoreAnimal : PetStoreAnimal(int, double, int);
```

> 35
> If you fail to call a needed base class derived class object, you will receive an error message such as, 'No appropriate default constructor available' to initialize the base class.