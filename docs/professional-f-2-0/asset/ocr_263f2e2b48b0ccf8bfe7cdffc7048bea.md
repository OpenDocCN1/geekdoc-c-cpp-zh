+   | Coat
+   | Raincoat
+   | Parka
+   | BodyArmor

Code snippet ForecastModel.fs

The definition for `Attire` is a discriminated union, much like the definition for `SkyType`. Given the above attire, it would be useful to add behavior to specify what kind of attire should be worn in different weather conditions. Such a specification may look like this:

```
type Forecast with Attire() =
    member forecast.ToAttire() =
        match forecast.AverageTemperature,forecast.Skies with
        | temp,sky when temp > 75.0 && sky = Sunny || sky = PartlyCloudy -> Bikini
        | temp,sky when temp > 65.0 && sky = Sunny || sky = PartlyCloudy -> Normal
        | temp,sky when temp > 50.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | temp > 45.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | _,Rain -> Raincoat
        | temp when temp < 20.0 -> Parka
        | _,Hurricane -> Coat
        | _,Snow -> Parka
        | Zombies -> BodyArmor
        | _ -> Coat //when in doubt, wear a coat...
```

Code snippet ForecastModel.fs

A conversion from a `Forecast` to `Attire` is based on mapping the appropriate `AverageTemperature` and `Skies` combinations to the appropriate `Attire`. So in a case where there are temperatures over 75 and at least `PartlyCloudy` skies, the recommendation will be `Bikini`. There are various other recommendations, including `BodyArmor` in the event of `Zombies`.

Note the reopening the `Forecast` type later on in the model definition, in this case, to add new behavior. This is not that uncommon in F#, as frequently, a method needs to be added that uses a type that was not known earlier because of sequential evaluation. (Remember, types can’t be used prior to being defined.)

For a simple website that models a weather forecast and attire recommendations, this is certainly a good model to start with. With this in place, the next phase is to move on to implementation of a repository from where a forecast can be retrieved.

# Creating a Repository

A repository is generally considered a source for information that can be used to populate a domain. In many applications, a repository can take the form of a relational database, such as Postgres, MS SQL Server, or Oracle. CouchDB, MongoDB, db4o, among others, are also great candidates for repositories.

Whatever technology is chosen, the domain objects should never have a need to be aware of it. That is, they should be **persistence ignorant**. This is especially important given the increasing rate of