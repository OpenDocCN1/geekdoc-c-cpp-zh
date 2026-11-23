```
System.Console.WriteLine("Rockin' {0}!", city)

type Fan(home : string, favBand : RockBand) as f =
    do
        favBand.OnConcert.AddHandler(
            System.EventHandler(f.FavoriteBandComingToTown))
        member f.FavoriteBandComingToTown(
            (_ : obj),
            (args : System.EventArgs) =
                let args' = args :?> ConcertEventArgs
                if home = cea.City then
                    System.Console.WriteLine("I'm SO going!")
                else
                    System.Console.WriteLine("Darn")
```

The "_" in the `FavoriteBandComingToTown` method is the placeholder argument name, indicating the method never uses it and therefore feels no need to give it a name, and the `?:` name in the method body is the dynamic downcast operator, as described more in Chapter 9, to convert the passed parameter to a `ConcertEventArgs` type.

Stylistically, the event handler in the `Fan` class will often be an anonymous function, written like so:

```
type Fan(home : string, favBand : RockBand) as f =
    do
        favBand.OnConcert.AddHandler(
            fun (_ : obj) (args : System.EventArgs) ->
                let cea = args :?> ConcertEventArgs
                if home = cea.City then
                    System.Console.WriteLine("I'm SO going!")
                else
                    System.Console.WriteLine("Darn")
        )
```

There is no structural difference between the two approaches (anonymous event handler vs. named method), so developers should choose whichever approach more to their sense of aesthetics.

# Beyond DelegateEvents: Events

As it stands, the support for events in F# demonstrated thus far is somewhat lukewarm — a good argument could be made that the support for events found in C# or Visual Basic rivals or even surpasses this. However, F# also adds additional support for handling events in a more functional style via the `Event` module, such as processing events in a stream using pipelines and filters. (Currying is covered in Chapter 13, and pipelining is covered in Chapter 17.)

For example, the `Event.add` function will take a function (member or otherwise) and register it on the exposed event, and `Event.filter` will take a function yielding a Boolean result, and only pass the event on if the filter function returns true:

```
rb.OnConcert
|> Event.filter
    (fun evArgs ->
        let cea = evArgs :?> ConcertEventArgs
```