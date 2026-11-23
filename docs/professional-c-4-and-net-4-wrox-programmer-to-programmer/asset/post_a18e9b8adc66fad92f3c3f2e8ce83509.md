
```
```
// Put your code here
    return m_Null;
}

public static SqlCoordinate Null
{
    get
    {
        SqlCoordinate h = new SqlCoordinate();
        h.m_Null = true;
        return h;
    }
}

public static SqlCoordinate Parse(SqlString s)
{
    if (s.IsNull)
        return Null;
    SqlCoordinate u = new SqlCoordinate();
    // Put your code here
    return u;
}

// This is a place-holder method
public string Method1()
{
    // Insert method code here
    return "Hello";
}

// This is a place-holder static method
public static SqlString Method2()
{
    // Insert method code here
    return new SqlString("Hello");
}

// This is a placeholder field member
public int var1;
// private member
private bool m_Null;
}
```

Because this type can also be used directly from client code, it is a good idea to add a namespace, which is not done automatically.

The struct SqlCoordinate implements the interface INullable. The interface INullable is required for UDTs because database types can also be null. The attribute SqlUserDefinedType is used for automatic deployment with Visual Studio for UDTs. The argument Format.Native defines the serialization format to be used. Two serialization formats are possible: Format.Native and Format.UserDefined. Format.Native is the simple serialization format where the engine performs serialization and deserialization of instances. This serialization allows only value types (predefined and structs of value types). Reference types (which include the string type) require the UserDefined serialization format. With the SqlCoordinate struct, the data types to serialize are of type int and bool, which are value types.

Using Format.UserDefined requires the interface IBinarySerializable to be implemented. The IBinarySerializable interface provides custom implementation for user-defined types. Read() and Write() methods must be implemented for serialization of the data to a BinaryReader and a BinaryWriter.

```
namespace Wrox.ProCSharp.SqlServer
{
   [Serializable]
   [SqlUserDefinedType(Format.Native)]
   public struct SqlCoordinate : INullable
   {
      private int longitude;
      private int latitude;
      private bool isNull;
   }
```

The attribute SqlUserDefinedType allows setting several properties, which are shown in the following table.

| SQLUSERDEFINEDTYPE ATTRIBUTE PROPERTY | DESCRIPTION |
| :--- | :--- |
| Format | The property Format defines how the data type is stored within SQL Server. Currently supported formats are Format.Native and Format.UserDefined. |
| IsByteOrdered | If the property IsByteOrdered is set to true, it is possible to create an index for the data type, and it can be used with GROUP BY and ORDER BY SQL statements. The disk representation will be used for binary comparisons. Each instance can have only one serialized representation, so binary comparisons can succeed. The default is false. |
| IsFixedLength | If the disk representation of all instances is of the same size, IsFixedLength can be set to true. |
| MaxByteSize | The maximum number of bytes needed to store the data is set with MaxByteSize. This property is specified only with a user-defined serialization. |
| Name | With the Name property, a different name of the type can be set. By default the name of the class is used. |
| ValidationMethodName | With the ValidationMethodName property a method name can be defined to validate instances when the deserialization takes place. |

To represent the direction of the coordinate, the enumeration Orientation is defined:

```
public enum Orientation
{
   NorthEast,
   NorthWest,
   SouthEast,
   SouthWest
}
```

This enumeration can be used only within methods of the struct SqlCoordinate, not as a member field, because enumerations are not supported by the native serialization format although enums are based on number types. Future versions may support enums with the native format in SQL Server.

The struct SqlCoordinate specifies some constructors to initialize the longitude, latitude, and isNull variables. The variable isNull is set to true if no values are assigned to longitude and latitude, which is the case in the default constructor. A default constructor is needed with UDTs.

With the worldwide coordinate system, longitude and latitude are defined with degrees, minutes, and seconds. Vienna, Austria has the coordinates 48° 14' longitude and 16° 20' latitude. (The symbols '°', "'", and '"' represent degrees, minutes, and seconds, respectively.)

With the variables `longitude` and `latitude`, the longitude and latitude values are stored using seconds. The constructor with seven integer parameters converts degrees, minutes, and seconds to seconds, and sets the longitude and latitude to negative values if the coordinate is based in the South or West:

```csharp
public SqlCoordinate(int longitude, int latitude)
{
    this.IsNull = false;
    this.Longitude = longitude;
    this.Latitude = latitude;
}
```

```csharp
public SqlCoordinate(int longitudeDegrees, int longitudeMinutes,
    int longitudeSeconds, int latitudeDegrees, int latitudeMinutes,
    int latitudeSeconds, Orientation orientation)
{
    this.IsNull = false;
    this.Longitude = longitudeSeconds + 60 * longitudeMinutes + 3600 *
        longitudeDegrees;
    this.Latitude = latitudeSeconds + 60 * latitudeMinutes + 3600 *
        latitudeDegrees;
    switch (orientation)
    {
        case Orientation.SouthWest:
            Longitude = -longitude;
            Latitude = -latitude;
            break;
        case Orientation.SouthEast:
            Longitude = -longitude;
            break;
        case Orientation.NorthWest:
            Latitude = -latitude;
            break;
    }
}
```

The `INullable` interface defines the property `IsNull`, which must be implemented to support nullability. The static property `Null` is used to create an object that represents a null value. In the `get` accessor a `SqlCoordinate` object is created, and the `IsNull` field is set to true:

```csharp
public bool IsNull
{
    get
    {
        return isNull;
    }
}
```

```csharp
public static SqlCoordinate Null
{
    get
    {
        return new SqlCoordinate { IsNull = true };
    }
}
```

A UDT must be converted from and to a string. For conversion to a string, the `ToString()` method of the `Object` class must be overridden. The variables `Longitude` and `latitude` are converted in the following code for a string representation to show the degrees, minutes, and seconds notation:

```csharp
public override string ToString()
{
    if (this.IsNull)
        return null;

    char northSouth = longitude > 0 ? "N" : "S";
    char eastWest = latitude > 0 ? "E" : "W";

    int longitudeDegrees = Math.Abs(longitude) / 3600;
    int remainingSeconds = Math.Abs(longitude) % 3600;
    int longitudeMinutes = remainingSeconds / 60;
    int longitudeSeconds = remainingSeconds % 60;

    int latitudeDegrees = Math.Abs(latitude) / 3600;
    remainingSeconds = Math.Abs(latitude) % 3600;
    int latitudeMinutes = remainingSeconds / 60;
    int latitudeSeconds = remainingSeconds % 60;

    return string.Format("{0}°{1}'{2}\"{3} {4}'{5}\"{6} {7}'{8}\"",
        longitudeDegrees, longitudeMinutes, longitudeSeconds,
        northSouth, latitudeDegrees, latitudeMinutes,
        latitudeSeconds, eastWest);
}
```

Conversion from a string happens with the Parse() method. The string that is entered from the user is represented in the SqlString parameter of the static method Parse(). First, the Parse() method checks if the string represents a null value, in which case the null property is invoked to return an empty SqlCoordinate object. If the SqlString s does not represent a null value, the text of the string is converted to pass the longitude and latitude values to the SqlCoordinate constructor:

```
public static SqlCoordinate Parse(SqlString s)
{
    if (s.IsNull)
    return SqlCoordinate.Null;

    try
    {
    string[] coordinates = s.Value.Split(',');
    char[] separators = { '°', '\'', '"', ' ' };
    string[] longitudeVals = coordinates[0].Split(separators);
    string[] latitudeVals = coordinates[1].Split(separators);

    if (longitudeVals.Length == 4 && latitudeVals.Length == 4)
    throw new ArgumentException(
    "Argument has a wrong syntax. " +
    "This syntax is required: 37°47'0\"N,122°26'0\"W");

    Orientation orientation;
    if (longitudeVals[3] == "N" && latitudeVals[3] == "E")
    orientation = Orientation.NorthEast;
    else if (longitudeVals[3] == "S" && latitudeVals[3] == "W")
    orientation = Orientation.SouthWest;
    else if (longitudeVals[3] == "S" && latitudeVals[3] == "E")
    orientation = Orientation.SouthEast;
    else
    orientation = Orientation.NorthWest;

    return new SqlCoordinate(
    int.Parse(longitudeVals[0]), int.Parse(longitudeVals[1]),
    int.Parse(longitudeVals[2]), int.Parse(latitudeVals[0]),
    int.Parse(latitudeVals[1]), int.Parse(latitudeVals[2]),
    orientation);
    }
    catch (FormatException ex)
```
