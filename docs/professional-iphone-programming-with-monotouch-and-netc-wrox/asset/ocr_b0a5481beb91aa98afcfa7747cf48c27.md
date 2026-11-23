To get access to the Address Book you need to create a new ABAddressBook object. This object type exposes a few different methods to gather data from the Address Book. These methods are shown in bold in Listing 11-3.

# LISTING 11-3: Accessing the Address Book object

```
using MonoTouch.AddressBook;

...

ABAddressBook adBook = new ABAddressBook();

// Groups can define a section of contacts
// Used if you've synced contacts from another machine.
ABGroup[] allGroups = adBook.GetGroups();
Console.WriteLine ("Group Count: " + allGroups.Count());

// Gets an array of ABPerson objects
ABPerson[] allPeople = adBook.GetPeople();
Console.WriteLine ("People Count: " + allPeople.Count());

// Gets People with First or Last Name "Fred"
ABPerson[] allFreds = adBook.GetPeopleWithName ("Fred");
Console.WriteLine ("Fred Count: " + allFreds.Count());

// If you already know the Id, you can get an individual person
int personRecordId = 57;
ABPerson person = adBook.GetPerson(personRecordId);
```

> When you are starting out with iPhone development, the iPhone simulator’s address book will be empty. To make sure the code in Listing 11-3 works, you want to add someone called “Fred” as a contact. Chances are you will not have an ID for an individual person so you may also want to comment this code out too.

If you look at the person object created, you see many properties you would expect such as FirstName, LastName, and Birthday; however, also notice there is no TelephoneNo property. This is because the data for properties such as e-mail addresses, phone numbers, and URLs comes in a typed ABMultiValue object. There are a few methods you call to extract this information as needed. Listing 11-4 shows an example of getting back a list of phone numbers and e-mail addresses when you already have an array of people.

# LISTING 11-4: Accessing phone and e-mail information

```
foreach(var person in allPeople)
{
    var phones = person.GetPhones();
```