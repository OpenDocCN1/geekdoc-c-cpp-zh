# LISTING 10.1 continued

```
Social Security Number: 958-47-3625
Current hours: 40
Paid: 422.0
----------------------------------------
Name: Norm
Address: 987 Suds Blvd.
Phone: 555-8374
Thanks!
----------------------------------------
Name: Cliff
Address: 321 Duds Lane
Phone: 555-7282
Thanks!
----------------------------------------
```

# LISTING 10.2

```
//**********************************************************
//  Staff.java       Author: Lewis/Loftus
//
//  Represents the personnel staff of a particular business.
//**********************************************************

public class Staff
{
   private StaffMember[] stafflist;

   //-----------------------------------------------------------------
   //  Constructor: Sets up the list of staff members.
   //-----------------------------------------------------------------
   public Staff ()
   {
      staffList = new StaffMember[6];

      staffList[0] = new Executive ("Sam", "123 Main Line",
         "555-0469", "123-45-6789", 2423.07);
```