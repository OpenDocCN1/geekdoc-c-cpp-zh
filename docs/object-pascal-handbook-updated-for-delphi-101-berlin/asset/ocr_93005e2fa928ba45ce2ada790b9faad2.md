```
function TDate.LeapYear: Boolean;
begin
  // call IsLeapYear in SysUtils and YearOf in DateUtils
  Result := IsLeapYear (YearOf (fDate));
end;
```

Notice also how the code to use the class cannot refer to the Year value any more, but it can only return information about the date object as allowed by its methods:

```
var ADay: TDate;
begin
  // create
  ADay := TDate.Create;

  // use
  ADay.SetValue (1, 1, 2016);
  ADay.Increase;

  if ADay.LeapYear then
    Show ('Leap year: ' + ADay.GetText);

  // free the memory (for non ARC platforms)
  ADay.Free;
```

The output is not much different than before:

| Leap year: 1/2/2016

# When Private Is Really Private

I have already mentioned that, differently from most other OOP languages, in Object Pascal class access specifiers like private and protected only restrict access to given class members from code outside the unit in which the class is declared. In other words, any global function or any method of a class written in the same unit can access the private data of any class in the unit. To overcome this anomaly (compared to other languages and compared to the concept of encapsulation), the language introduced also the strict private and strict protected specifiers.

These two specifiers work in the way you'd probably expect and followed by most other OOP languages, which means that other classes even within the same unit cannot access strict private symbols of a class and can access strict protected symbols only if they inherit from that class.

Even if these strict access specifier offer a better and safer implementation of encapsulation, most Object Pascal developers tend to stick with the classic, loose version, and simply avoid bypassing the rules in their code.