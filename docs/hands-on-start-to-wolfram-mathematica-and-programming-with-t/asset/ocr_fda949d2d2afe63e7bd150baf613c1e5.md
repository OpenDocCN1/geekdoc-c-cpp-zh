The natural language processing in free-form input can also usually compare two pieces of information. For example, free-form input can be used to compare the elevation for two specific cities.

```
elevation of boston massachusetts versus the elevation of chicago illinois
{CityData[{"Boston", "Massachusetts", "UnitedStates"}, "Elevation"],
CityData[{"Chicago", "Illinois", "UnitedStates"}, "Elevation"]}
{ 14 m , 179 m }
```

The free-form input parser is very flexible, so it can accept things like "vs." instead of "versus," used in the preceding example.

Some of the data commands have arguments that allow a group of data to be queried. This can be used as a shortcut to fetch only data of interest instead of fetching more than is necessary and then using filtering techniques. An example is the use of **Large** with **CityData** to find all large cities in a region, with large cities being defined as having a population above 100,000.

```
CityData[{"Large", "Illinois", "UnitedStates"}]
```

+   { Chicago , Aurora , Rockford , Joliet , Naperville , Springfield , Peoria , Elgin }

Using the approach in the preceding example might be easier than using a command like **Select** to filter the data, although using **Select** does give the user more fine-grained control. For example, **Select** can return all cities with a population above 50,000, or above 500,000, or above 712,684, or whatever number is important for your project.