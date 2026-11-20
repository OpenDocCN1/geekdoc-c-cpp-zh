```
4 public class Validate {
5 public static void main(String[] args) {
6 // get user input
7 Scanner scanner = new Scanner(System.in);
8 System.out.print("Please enter first name:");
9 String firstName = scanner.nextLine();
10 System.out.print("Please enter last name:");
11 String lastName = scanner.nextLine();
12 System.out.print("Please enter address:");
13 String address = scanner.nextLine();
14 System.out.print("Please enter city:");
15 String city = scanner.nextLine();
16 System.out.print("Please enter state:");
17 String state = scanner.nextLine();
18 System.out.print("Please enter zip:");
19 String zip = scanner.nextLine();
20 System.out.print("Please enter phone:");
21 String phone = scanner.nextLine();
22 // validate user input and display error message
23 System.out.printf("%sValidate Result:");
24 if (!ValidateInput.validateFirstName(firstName)) {
25 System.out.print("Invalid first name");
26 } else if (!ValidateInput.validateLastName(lastName)) {
27 System.out.print("Invalid last name");
28 } else if (!ValidateInput.validateAddress(address)) {
29 System.out.print("Invalid address");
30 } else if (!ValidateInput.validateCity(city)) {
31 System.out.print("Invalid city");
32 } else if (!ValidateInput.validateState(state)) {
33 System.out.print("Invalid state");
34 } else if (!ValidateInput.validateZip(zip)) {
35 System.out.print("Invalid zip code");
36 } else if (!ValidateInput.validatePhone(phone)) {
37 System.out.print("Invalid phone number");
38 } else {
39 System.out.print("Valid input. Thank you.");
40 }
41 }
42 }
```

Fig. 14.21 | Input and validate data from user using the ValidateInput class. (Part 2 of 3.)