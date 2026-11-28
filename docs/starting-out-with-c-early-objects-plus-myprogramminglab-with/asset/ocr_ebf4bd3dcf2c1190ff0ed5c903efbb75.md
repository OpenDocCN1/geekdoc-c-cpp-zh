# Program 11-17 (continued)

```
20 {
21 cout << "Date-Of-Birth object for person "
22 << personID << " has been destroyed.\n";
23 }
24 };
25
26 class Country
27 {
28 string name;
29 public:
30 Country(string name) : name(name)
31 {
32 cout << "A Country object has been created.\n";
33 }
34 ~Country()
35 {
36 cout << "A Country object has been destroyed.\n";
37 }
38 };
39
40 class Person
41 {
42 string name;
43 Date dateOfBirth;
44 int personID; // Person identification number (PID)
45 Country *pCountry;
46 public:
47 Person(string name, string month, int day, int year, Country *pC):
48 name(name),
49 dateOfBirth(month, day, year), Person::uniquePersonID),
50 personID(Person::uniquePersonID),
51 pCountry(pC)
52 {
53 cout << "Person object "
54 << personID << " has been created.\n";
55 Person::uniquePersonID ++;
56 }
57 ~Person()
58 {
59 cout << "Person object "
60 << personID << " has been destroyed.\n";
61 }
62 };
63 static int uniquePersonID; // Used to generate PIDs
64 };
65
66 // Define the static class variable
67 int Person::uniquePersonID = 1;
68
69 int main()
70 { // Create a Country object
```