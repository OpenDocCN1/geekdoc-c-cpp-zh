```
{
    if (data != null)
    {
        data.Dispose();
        data = null;
    }
}
}
```

With the two EntityDataSource objects, the ContextCreating and ContextDisposing events are set to the corresponding event handlers, and performance is improved.

> NOTE Using the EntityDataSource control (or many of the other data source controls) offers the advantage of enabling you to build web applications very quickly. However, the disadvantage is that data access code is coupled in the UI. This doesn't help with unit testing and maintainability of the web application. The ObjectDataSource can solve this issue, separating data access code from the UI, as discussed next.

# Object Data Source

Whereas the EntityDataSource makes direct use of the ADO.NET Entity Framework, the ObjectDataSource can use a class with static or instance members and invoke these. This gives you a lot more flexibility to work with the data access code.

The RoomReservationFactory class implements the methods MeetingRooms, GetReservationsByRoom, and UpdateReservation:

```
using System.Collections.Generic;
using System.Data;
using System.Linq;

namespace ProCSharpSampleWeb.DataAccess
{
    public class RoomReservationFactory
    {
        public IEnumerable<MeetingRoom> MeetingRooms()
        {
            IEnumerable<MeetingRoom> rooms;
            using (RoomReservationEntities data = new RoomReservationEntities())
            {
                rooms = data.MeetingRooms.ToList();
            }
            return rooms;
        }

        public IEnumerable<Reservation> GetReservationsByRoom(int roomId)
        {
            IEnumerable<Reservation> reservations;
            using (RoomReservationEntities data = new RoomReservationEntities())
            {
                reservations = data.Reservations.Where(r => r.RoomId == roomId).ToList();
            }
            return reservations;
        }
    }
}
```