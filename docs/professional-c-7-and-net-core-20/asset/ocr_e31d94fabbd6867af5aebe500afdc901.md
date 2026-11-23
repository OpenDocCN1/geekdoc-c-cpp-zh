Firing the event is just a one-liner. However, this is only with C# 6. Before C# 6, firing the event was more complex. Here is the same functionality implemented before C# 6. Before firing the event, you need to check whether the event is null. Because between a null check and firing the event the event could be set to null by another thread, a local variable is used, as shown in the following example:

```
```csharp
EventHandler<CarInfoEventArgs> newCarInfo = NewCarInfo;
if (newCarInfo != null)
{
    newCarInfo(this, new CarInfoEventArgs(car));
}
```
```

Since C# 6, all this could be replaced by using null propagation, with a single code line as you've seen earlier.

Before firing the event, it is necessary to check whether the delegate NewCarInfo is not null. If no one subscribed, the delegate is null:

```
```csharp
protected virtual void RaiseNewCarInfo(string car)
{
    NewCarInfo?.Invoke(this, new CarInfoEventArgs(car));
}
```
```

# Event Listener

The class Consumer is used as the event listener. This class subscribes to the event of the CarDealer and defines the method NewCarIsHere that in turn fulfills the requirements of the EventHandler<CarInfoEventArgs> delegate with parameters of type object and CarInfoEventArgs (code file EventsSample/Consumer.cs):

```
```csharp
public class Consumer
{
    private string _name;
    public Consumer(string name) => _name = name;
    public void NewCarIsHere(object sender, CarInfoEventArgs e)
    {
        Console.WriteLine($"{_name}: car {e.Car} is new");
    }
}
```
```

Now the event publisher and subscriber need to connect. This is done by using the NewCarInfo event of the CarDealer to create a subscription with +=. The consumer Valtteri subscribes to the event, then the consumer Max, and next Valtteri unsubscribes with -= (code file EventsSample/Program.cs):

```
```csharp
class Program
{
    static void Main()
    {
        var dealer = new CarDealer();
        var valtteri = new Consumer("Valtteri");
        dealer.NewCarInfo += valtteri.NewCarIsHere;
        dealer.NewCar("Williams");

        var max = new Consumer("Max");
        dealer.NewCarInfo += max.NewCarIsHere;
        dealer.NewCar("Mercedes");
        dealer.NewCarInfo -= valtteri.NewCarIsHere;
        dealer.NewCar("Ferrari");
    }
}
```
```