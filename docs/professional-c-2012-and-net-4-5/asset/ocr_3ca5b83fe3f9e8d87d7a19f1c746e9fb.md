# Exporting Metadata

With exports, you can also attach metadata information. Metadata enables you to provide information in addition to a name and a type. This can be used to add capability information and to determine, on the import side, which of the exports should be used.

The exported Add method is now changed to add speed capabilities with the attribute ExportMetadata (code file WPFCalculator/Operations/Operation.cs):

```
[Export("Add", typeof(Func<double, double, double>))]
[ExportMetadata("speed", "fast")]
public double Add(double x, double y)
{
    return x + y;
}
```

To have the option to choose from another implementation of the Add method, another method with different speed capabilities but the same delegate type and name is implemented (code file WPFCalculator/Operations/Operation2.cs):

```
public class Operations2
{
    [Export("Add", typeof(Func<double, double, double>))]
    [ExportMetadata("speed", "slow")]
    public double Add(double x, double y)
    {
        Thread.Sleep(3000);
        return x + y;
    }
}
```

Because more than one exported Add method is available, the import definition must be changed. The attribute ExportMany is used if more than one export of the same name and type is available. This attribute is applied to an array or IEnumerable<T> interface. ImportMany is explained with more detail in the next section. For accessing metadata, an array of Lazy<T, TMetadata> can be used. The class Lazy<T, TMetadata> is used to support lazy loading of the type for Lazy<T>. TMetadata can be derived from Lazy<T> and supports, in addition to the base class, access to metadata with the metadata property. In the sample, the method is referenced by the delegate Func<double, double, double>, which is the first generic parameter of Lazy<T>. TMetadata, the second generic parameter is IDictionary<string, object> for the metadata collection. The ExportMetadata attribute can be used multiple times to add more than one capability, and it always consists of a key of type string and a value of type object (code file WPFCalculator/SimpleCalculator/Calculator.cs):

```
[ImportMany("Add", typeof(Func<double, double, double>))]
public Lazy<Func<double, double, double>, IDictionary<string, object>>[]
AddMethods { get; set; }
// /Import("Add", typeof(Func<double, double, double>))]
// /public Func<double, double, double> Add { get; set; }
```

The call to the Add method is now changed to iterate through the collection of Lazy<Func<double, double, double>, IDictionary<string, object>> elements. With the Metadata property, the key for the capability is checked; if the speed capability has the value fast, the operation is invoked by using the Value property of Lazy<T> to get to the delegate:

```
case "*":
// result = AddIoperands[0], operands[1];
foreach (var addMethod in AddMethods)
```