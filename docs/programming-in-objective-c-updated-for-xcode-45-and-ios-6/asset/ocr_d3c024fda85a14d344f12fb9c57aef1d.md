+   - `-(void) removeObject: obj` Removes `obj` from the set
+   - `-(void) removeAllObjects` Removes all members of the receiver
+   - `-(void) unionSet: nset` Adds each member of `nset` to the receiver
+   - `-(void) minusSet: nset` Removes all members of `nset` from the receiver
+   - `-(void) intersectSet: nset` Removes all members from the receiver that are not also in `nset`

# Exercises

+   1. Look up the `NSCalendarDate` class in your documentation. Then add a new category to `NSCalendarDate` called `ElapsedDays`. In that new category, add a method based on the following method declaration:
+   `- (unsigned long) numberOfElapsedDays: (NSCalendarDate *) theDate;`
+   Have the new method return the number of elapsed days between the receiver and the argument to the method. Write a test program to test your new method. (Hint: Look at the `years:months:days:hours:minutes:seconds:sinceDate:` method.)

+   2. Modify the `lookup:` method developed in this chapter for the `AddressBook` class so that partial matches of a name can be made. The message expression `[myBook lookup: @"steve"]` should match an entry that contains the string `steve` anywhere within the name.

+   3. Modify the `lookup:` method developed in this chapter for the `AddressBook` class to search the address book for all matches. Have the method return an array of all such matching address cards, or `nil` if no match is made.

+   4. Add new fields of your choice to the `AddressCard` class. Some suggestions are separating the name field into first and last name fields, and adding address (perhaps with separate state, city, zip, and country fields) and phone number fields. Write appropriate setter and getter methods, and ensure that the print and list methods properly display the fields.

+   5. After completing exercise 3, modify the `lookup:` method from exercise 2 to perform a search on all the fields of an address card. Can you think of a way to design your `AddressCard` and `AddressBook` classes so that the latter does not have to know all the fields stored in the former?

+   6. Add the method `removeName:` to the `AddressBook` class to remove someone from the address book given this declaration for the method:
+   `- (BOOL) removeName: (NSString *) theName;`
+   Use the `lookup:` method developed in exercise 2. If the name is not found or if multiple entries exist, have the method return `no`. If the person is successfully removed, have it return `yes`.