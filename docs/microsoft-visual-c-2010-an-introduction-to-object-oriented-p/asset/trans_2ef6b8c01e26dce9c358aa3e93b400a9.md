

An **implicit parameter** is undeclared and gets its value automatically.

An **auto-implemented property** is one in which the code within the accessors is created automatically. The only action in the set accessor is to assign a value to the associated field, and the only action in the get accessor is to return the associated field value.

**Automatic properties** are auto-implemented properties.

A **backing field** is a field that has a property coded for it.

The **this reference** is the reference to an object that is implicitly passed to an instance method of its class.

A **constructor** is a method that instantiates (creates an instance of) an object.

A **default constructor** is a parameterless constructor.

The **default value of an object** is the value initialized with a default constructor.

A **parameterless constructor** is one that takes no arguments.

A **constructor initializer** is a clause that indicates another instance of a class constructor should be executed before any statements in the current constructor body.

An **object initializer** allows you to assign values to any accessible members or properties of a class at the time of instantiation without calling a constructor with parameters.

The **CompareTo()** method of the IComparable interface compares one object to another and returns an integer.

An **interface** is a collection of abstract methods (and perhaps other members) that can be used by any class, as long as the class provides a definition to override the interface's do-nothing, or abstract, method definitions.

When a method **overrides** another, it takes precedence over the method, hiding the original version.

The **IComparable interface** contains the definition for the CompareTo() method.

An instance method's **invoking object** is the object referenced by this.

A **destructor** contains the actions you require when an instance of a class is destroyed.

## Review Questions

- 1. An object is a(n) ________ of a class.
  - a. child
  - b. institution
  - c. instantiation
  - d. relative

- 2. A class header or class definition can contain all of the following except ________.
  - a. an optional access modifier
  - b. the keyword class
  - c. an identifier
  - d. initial field values

- 3. Most fields in a class are created with the modifier.
  - a. public
  - b. protected
  - c. new
  - d. private

- 4. Most methods in a class are created with the modifier.
  - a. public
  - b. protected
  - c. new
  - d. private

- 5. Instance methods that belong to individual objects are ________ static methods.
  - a. always
  - b. usually
  - c. occasionally
  - d. never

- 6. To allocate memory for an object instantiation, you must use the ______ operator.
  - a. mem
  - b. alloc
  - c. new
  - d. instanti

- 7. Assume you have created a class named MyClass. The header of the MyClass constructor can be ______.
  - a. public void MyClass()
  - b. public MyClassConstructor()
  - c. Either of these can be the constructor header.
  - d. Neither of these can be the constructor header.

- 8. Assume you have created a class named MyClass. The header of the MyClass constructor can be ______.
  - a. public MyClass()
  - b. public MyClass (double d)
  - c. Either of these can be the constructor header.
  - d. Neither of these can be the constructor header.

- 9. Assume you have created a class named DemoCar. Within the Main() method of this class, you instantiate a Car object named myCar and the following statement executes correctly: Console.WriteLine("The Car gets {0} miles per gallon", myCar.ComputeMpg()); Within the Car class, the ComputeMpg() method can be ______.
  - a. public and static
  - b. public and nonstatic
  - c. private and static
  - d. private and nonstatic

- 10. Assume you have created a class named TermPaper that contains a character field named letterGrade. You also have created a property for the field. Which of the following cannot be true?
  - a. The property name is letterGrade.
  - b. The property is read-only.
  - c. The property contains a set accessor that does not allow a grade lower than 'C'.
  - d. The property does not contain a get accessor.

- 11. A this reference is ________.
  - a. implicitly passed to nonstatic methods
  - b. implicitly passed to static methods
  - c. explicitly passed to nonstatic methods
  - d. explicitly passed to static methods

- 12. When you use an instance variable within a class's nonstatic methods, you ________ explicitly refer to the method's this reference.
  - a. must
  - b. can
  - c. cannot
  - d. should (even though it is not required)

- 13. A class's default constructor ________.
  - a. sets numeric fields to 0
  - b. is parameterless
  - c. both of these
  - d. none of these

- 14. Assume you have created a class named Chair with a constructor defined as Chair(int height). Which of the following overloaded constructors could coexist with the Chair constructor without ambiguity?
  - a. Chair(int legs)
  - b. Chair(int height, int legs)
  - c. both of these
  - d. none of these

- 15. Which of the following statements correctly instantiates a House object if the House class contains a single constructor with the declaration House(int bedrooms, double price)?
  - a. House myHouse = new House();
  - b. House myHouse = new House(3, 125000.00);
  - c. House myHouse = House(4, 200,000.00);
  - d. two of these

- 16. You explicitly call a destructor __________.
  - a. when you are finished using an object
  - b. when an object goes out of scope
  - c. when a class is destroyed
  - d. You cannot explicitly call a destructor.

- 17. In a program that creates five object instances of a class, the constructor executes __________ time(s) and the destructor executes __________ time(s).
  - a. one; one
  - b. one; five
  - c. five; one
  - d. five; five

18. Suppose you declare a class named Furniture that contains a string field named woodType and a conventionally named property with a get accessor. When you declare an array of 200 Furniture objects named myChairs, which of the following accesses the last Furniture object's wood type?
  - a. Furniture.Get(woodType[199])
  - b. myChairs[199].WoodType()
  - c. myChairs.WoodType[199]
  - d. myChairs[199].WoodType

19. A collection of methods that can be used by any class, as long as the class provides a definition to override the collection's abstract definitions, is ____________.
  - a. a superclass
  - b. a polymorph
  - c. a perimeter
  - d. an interface

20. When you create a class whose members clients are likely to want to compare using the Array.Sort() or Array.BinarySearch() method, you must ____________.
  - a. include at least one numeric field within the class
  - b. write a CompareTo() method for the class
  - c. be careful not to override the existing IComparable.CompareTo() method
  - d. Two of these are true.

## Exercises

- 1. Create a class named Pizza. Data fields include a string for toppings (such as pepperoni), an integer for diameter in inches (such as 12), and a double for price (such as 13.99). Include properties to get and set values for each of these fields. Create a class named TestPizza that instantiates one Pizza object and demonstrates the use of the Pizza set and get accessors. Save this class as TestPizza.cs.

Your instructor might ask you to create the programs described in these exercises either as console-based or GUI applications.

- 2. Create a class named HousePlant. A HousePlant has fields for a name (for example, "Philodendron"), a price (for example, 29.99), and a value indicating whether the plant has been fed in the last month (for example, true). Include properties that contain get and set accessors for each field. Create a class named DisplayHousePlants that instantiates three HousePlant objects. Demonstrate the use of each property for each object. Save the file as DisplayHousePlants.cs.

- 3. Create a class named Circle with fields named radius, area, and diameter. Include a constructor that sets the radius to 1. Also include public properties for each field. The Radius property should have get and set accessors, but Area and Diameter should be read-only. The set accessor for the radius should also provide values for the diameter and area. (The diameter of a circle is twice its radius; the area is pi multiplied by the square of the radius. You can use the public Math class property Math.PI for the value of pi.) Create a class named TestCircles whose Main() method declares three Circle objects. Assign a small radius value to one Circle and assign a larger radius value to another Circle. Do not assign a value to the radius of the third circle; instead, retain the value assigned at construction. Display the radius, diameter, and area for each Circle. (Display the area to two decimal places.) Save the program as TestCircles.cs.

- 4. Create a class named Square that contains fields for area and the length of a side and whose constructor requires a parameter for the length of one side of a Square. The constructor assigns its parameter to the length of the Square's side field and calls a private method that computes the area field. Also include read-only properties to get a Square's side and area. Create a class named DemoSquares that instantiates an array of ten Square objects with sides that have values of 1 through 10. Display the values for each Square. Save the class as DemoSquares.cs.

- 5. Create a class named GirlScout that contains fields for a Girl Scout's name, troop number, and dues owed. Include a constant static field that contains the last words of the Girl Scout motto ("to obey the Girl Scout law"). Include overloaded constructors that allow you to set all three non-static Girl Scout fields to default values or to parameter values. Also include properties for each field. Create a class named DemoScouts that instantiates two GirlScout objects and displays their values. Create one object to use the default

