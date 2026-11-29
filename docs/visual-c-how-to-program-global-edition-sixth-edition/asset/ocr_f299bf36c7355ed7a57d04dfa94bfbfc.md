```
// use method Distinct to select unique last names
Console.WriteLine("\nUnique employee last names:");
foreach (var element in lastNames.Distinct())
{
   Console.WriteLine(element);
}

// use LINQ to select first and last names
var names =
   from e in employees
   select new { e.FirstName, e.LastName };

// display full names
Console.WriteLine("\nFull names only:");
foreach (var element in names)
{
   Console.WriteLine(element);
}

Console.WriteLine();
}
```

```
Original array:
Jason        Red      $5,000.00
Ashley       Green    $7,600.00
Matthew      Indigo   $3,587.50
James        Indigo   $4,700.77
Luke         Indigo   $6,200.00
Jason        Blue     $3,200.00
Wendy        Brown    $4,236.40

Employees earning in the range $4,000.00-$6,000.00 per month:
Jason        Red      $5,000.00
James        Indigo   $4,700.77
Wendy        Brown    $4,236.40

First employee when sorted by name:
Jason        Blue     $3,200.00

Unique employee last names:
Red
Green
Indigo
Blue
Brown

Names only:
{ FirstName = Jason, LastName = Red }
{ FirstName = Ashley, LastName = Green }
{ FirstName = Matthew, LastName = Indigo }
{ FirstName = James, LastName = Indigo }
{ FirstName = Luke, LastName = Indigo }
{ FirstName = Jason, LastName = Blue }
{ FirstName = Wendy, LastName = Brown }
```