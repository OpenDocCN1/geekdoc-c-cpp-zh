```
19: void setLastName(const String &lName)
20: {
21: void setAddress(const String &newAddress)
22: {
23: void setSalary(long newSalary) { salary = newSalary; }
24: private:
25: String firstName;
26: String lastName;
27: String address;
28: long salary;
29: };
30:
31: Employee::Employee():
32: firstName(""),
33: lastName(""),
34: address(""),
35: salary(0)
36: {}
37:
38: Employee::Employee(char *newFirstName, char *newLastName,
39: char *newAddress, long newSalary):
40: firstName(newFirstName),
41: lastName(newLastName),
42: address(newAddress),
43: salary(newSalary)
44: {}
45:
46: Employee::Employee(const Employee &rhs):
47: firstName(rhs.getFirstName()),
48: lastName(rhs.getLastName()),
49: address(rhs.getAddress()),
50: salary(rhs.getSalary())
51: {}
52:
53: Employee::~Employee() {}
54:
55: Employee & Employee::operator=(const Employee& rhs)
56: {
57: if (this == &rhs)
58: return *this;
59:
60: firstName = rhs.getFirstName();
61: lastName = rhs.getLastName();
62: address = rhs.getAddress();
63: salary = rhs.getSalary();
64:
65: return *this;
66: }
67:
68: int main()
69: {
70: Employee edie("Jane", "Doe", "1461 Shore Parkway", 20000);
71: edie.setSalary(50000);
72: String lastName("Levine");
73: edie.setLastName(lastName);
74: edie.setFirstName("Edythe");
```