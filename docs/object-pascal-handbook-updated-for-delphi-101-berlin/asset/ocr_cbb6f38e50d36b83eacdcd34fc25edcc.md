```
Result := MyDate.Year.ToString + ',' +
MyDate.Month.ToString + ',' +
MyDate.Day.ToString;
end;
```

Each call to this function involves a complete copy of the record's data. To avoid the copy, and to possibly make a change to the original record you have to explicitly use a reference parameter. This is highlighted by the following procedure, that makes some changes to a record passed as parameter:

```
procedure IncreaseYear (var MyDate: TMyDate);
begin
Inc (MyDate.Year);
end;
var
ADay: TMyDate;
begin
ADay.Year := 2016;
ADay.Month := 3;
ADay.Day := 18;
IncreaseYear (ADay);
Show (MyDateToString (ADay));
```

Given the year field of the original record value is increased by the procedure call, the final output is one year later than the input:

```
2017.3.18
```

# Using Arrays of Records

As I mentioned, arrays represent a data structure repeated several times, while records a single structure with different elements. Given these two type constructors are orthogonal, it is very common to use them together, defining arrays of records (while it is possible but uncommon to see records of arrays).

The array code is just like that of any other array, with each array element taking the size of the specific record type. While we'll see later how to use more sophisticated collection or container classes (for lists of elements), there is a lot in terms of data management you can achieve with arrays of records.

In the RecordsTest application project I've added an array of the TMyDate type, which can be allocated, initialized and used with code like the following:

```
var
DatesList: array of TMyDate;
I: Integer;
begin
// allocate array elements
```