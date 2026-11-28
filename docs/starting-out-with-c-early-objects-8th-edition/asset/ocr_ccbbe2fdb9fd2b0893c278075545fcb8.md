# Program 7-14 (continued)

```
31
32 int main()
33 {
34     // Define a PetInfo structure variable called pet
35     PetInfo pet;
36
37     // Assign values to the pet member variables.
38     // Notice that cost.misc is not assigned a value,
39     // so it remains 0, as set by the constructor.
40     pet.name = "Sassy";
41     pet.type = "cat";
42     pet.age = 5;
43     pet.cost.food = 300.00;
44     pet.cost.medical = 200.00;
45     pet.cost.license = 7.00;
46
47     // Display the total annual costs for the pet
48     cout << fixed << showpoint << setprecision(2);
49     cout << "Annual costs for my " << pet.age << "-year-old "
50         << pet.type << " " << pet.name << " are $"
51         << (pet.cost.food + pet.cost.medical +
52         pet.cost.license + pet.cost.misc) << endl;
53     return 0;
54 }
```

# Sample Output

Annual costs for my 5-year-old cat Sassy are $507.00

# Checkpoint

+   7.26 Write a structure declaration for a structure named Student that holds the following data about a student:
+   ID (int)
+   entry year (int)
+   GPA (double)
+   
+   Then write definition statements that create the following two student variables and initialize them using initialization lists.
+   Variable s1 should have ID number 1234, entry year 2008, and GPA 3.41.
+   Variable s2 should have ID number 5678 and entry year 2010. The GPA member should be left uninitialized.

+   7.27 Write a structure declaration for a structure named Account that holds the following data about a savings account. Include a constructor that allows data values to be passed in for all four members.
+   Account number (string)
+   Account balance (double)
+   Interest rate (double)
+   Average monthly balance (double)