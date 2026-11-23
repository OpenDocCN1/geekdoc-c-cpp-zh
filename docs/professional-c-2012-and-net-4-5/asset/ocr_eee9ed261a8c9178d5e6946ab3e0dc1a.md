```
```csharp
public void UpdateReservation(Reservation reservation)
{
    using [RoomReservationEntities data = new RoomReservationEntities()
    {
        data.Reservations.Attach(reservation);
        data.ObjectStateManager.ChangeObjectState(reservation,
        EntityState.Modified);
        data.SaveChanges();
    }
}
```
```

Using an ObjectDataSource, you can define methods to select, update, insert, and delete from the RoomReservationFactory class, as shown in Figure 40-24. Then the data source can be used similarly to the EntityDataSource as before.

![](bbox=[0.153, 0.333, 0.75, 0.713])

# FIGURE 40-24

# SECURITY

Another important aspect of ASP.NET web applications is using authentication and authorization. In the previous chapter, the Membership and Roles APIs have been discussed. This chapter covers calling these APIs with the help of available web server controls.