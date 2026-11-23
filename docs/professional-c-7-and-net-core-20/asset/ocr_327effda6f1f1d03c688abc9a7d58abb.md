bound property MinDate, and the events CalendarViewDayItemChanging and SelectedDatesChanged are assigned to event handlers (code file DataSelectionSample/MainPage.xaml):

```
```xml
<CalendarView x:Name="CalendarView" Margin="12" HorizontalAlignment="Center"
    SelectionMode="Multiple"
    FirstDayOfWeek="Monday"
    MinDate="{x:Bind MinDate, Mode=OneTime}" *
    CalendarViewDayItemChanging="OnDayItemChanging"
    SelectedDatesChanged="OnDatesChanged" />
```
```

With the code-behind, the MinDate property is just set to a predefined day. The user cannot use the calendar to go to a day before that (code file DataSelectionSample/MainPage.xaml.cs):

```
```csharp
public DateTimeOffset MinDate { get; } =
    DateTimeOffset.Parse("1/1/1965", new CultureInfo("en-US"));
```
```

With the OnDayItemChanging event handler, some days should be marked special. Days before today should be blocked out from a selection, and based on actual bookings, the day should be marked with colored lines.

To get the bookings, the method GetBookings is defined to return sample data. With a real app, you could get the data from a Web API or a database. The GetBookings method just returns bookings for a number of days from now (2, 3, 5, ...), and the number of bookings in a day (1, 4, 3, ...) by returning a tuple (code file DataSelectionSample/MainPage.xaml.cs):

```
```csharp
private IEnumerable<(DateTimeOffset, int)> GetBookings()
{
    int[] bookingDays = { 2, 3, 5, 8, 12, 13, 18, 21, 23, 27 };
    int[] bookingsPerDay = { 1, 4, 3, 6, 4, 5, 1, 3, 1, 1 };

    for (int i = 0; i < 10; i++)
    {
        yield return (DateTimeOffset.Now.Date.AddDays(bookingDays[i]),
            bookingsPerDay[i]);
    }
}
```
```

> NOTE Tuples and local functions are explained in Chapter 13, “Functional Programming.” The yield statement is covered in Chapter 12, “Language Integrated Query.”

The OnDayItemChanging method is invoked when the items of the CalendarView are displayed. Every displayed day invokes this method. The method OnDayItemChanging is implemented using local functions. The main block of this method contains a switch statement to switch based on data binding phases. The CalendarView control supports multiple phases to allow adapting the user interface in different iterations. The first phase is fast; after this phase, already some information can be displayed to the user. Every next phase follows later on. With later phases, information might be retrieved from a Web API, and this information will be updated.

In the implementation of OnDayItemChanging, in the first phase, the local function RegisterUpdateCallback is invoked to register the next call to the OnDayItemChanging event handler. In the second phase the dates are blocked out with the local function SetBlackoutDates. In the third phase, the bookings are retrieved (code file DataSelectionSample/MainPage.xaml.cs):

```
```csharp
private void OnDayItemChanging(CalendarView sender,
    CalendarViewDayItemChangingEventArgs args)
{
    switch (args.Phase)
    {
```
```