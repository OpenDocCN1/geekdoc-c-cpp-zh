```
// Equality test
if ( [set1 isEqualToSet: set2] == YES )
NSLog (@"set1 equals set2");
else
NSLog (@"set1 is not equal to set2");

// Membership test
if ( [set1 containsObject: INTtoOBJ(10)] == YES )
NSLog (@"set1 contains 10");
else
NSLog (@"set1 does not contain 10");

if ( [set2 containsObject: INTtoOBJ(10)] == YES )
NSLog (@"set2 contains 10");
else
NSLog (@"set2 does not contain 10");

// add and remove objects from mutable set set1
[set1 addObject: INTtoOBJ(4)];
[set1 removeObject: INTtoOBJ(10)];
NSLog (@"set1 after adding 4 and removing 10: ");
[set1 print];

// get intersection of two sets
[set1 intersectSet: set2];
NSLog (@"set1 intersect set2: ");
[set1 print];

// union of two sets
[set1 unionSet: set3];
NSLog (@"set1 union set3: ");
[set1 print];

[pool drain];
return 0;
}
```

# Program 15.16 Output

```
set1:
{ 3 10 1 5 }
set2:
{ 100 3 -5 }
set1 is not equal to set2
set1 contains 10
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 3 1 5 4 }
set1 intersect set2:
{ 1 3 }
set1 union set3:
{ 12 3 5 200 }
```