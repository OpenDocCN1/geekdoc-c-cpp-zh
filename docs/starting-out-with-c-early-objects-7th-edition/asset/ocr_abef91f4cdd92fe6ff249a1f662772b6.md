```
// set values
// define a structure variable called pet
petType pet;

// assign values to the pet member variables.
// Notice that code does not assigned a value
// to pet.age because it is set by the constructor.
pet.petName = "Sassy";
pet.type = "cat";
pet.breed = "Maine Coon";
pet.foodCost = 200.00;
pet.numOfPets = 1000;
pet.medicalCost = 300.00;

// display the total annual costs for the pet
cout << fixed << showpoint << setprecision(2);
cout << "Annual costs for my " << pet->petType << "year-old "
<< pet.petType << " breed " << pet.breed << " are $"
<< pet.totalCost() << pet.medicalCost << endl);

return 0;
}
```

```
Annual costs for my 5-year-old cat Maine Coon are $657.00
```

# Checkpoint

7.26 Write a structure declaration for a structure named student that holds the following data about a student:
ID (int)
entry year (int)
GPA (double)

Then write definition statements that create the following two student variables and initialize them using initialization lists:

Variable s1 should have ID number 1234, entry year 2008, and GPA 3.41.

Variable s2 should have ID number 5678 and entry year 2010. The GPA member should be