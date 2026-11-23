individual data members contained therein. Like most programming keywords, those that apply to WCF contracts are best understood in the context of actual code (see Listing 10.1).

# LISTING 10.1: An Interface Marked with WCF Attributes

```
[ServiceContract]
public interface IProvider
{
    [OperationContract]
    string[] GetAllProviderCodes();

    [OperationContract]
    string GetProviderName(string strProviderCode);

    [OperationContract]
    Rate GetProviderRate(string strProviderCode, DateTime dtWhen);
}
```

Listing 10.1 shows code taken from the WCF service sample that appears later in this chapter. In the example, the IProvider interface has been decorated with the appropriate service contract attributes so that the marked methods are available to clients. A WCF service is defined in terms of methods from a specific interface. The use of interfaces maps well to the ideas around a service contract, which describe the basic syntax of the service contract without including a specific implementation. As shown in the example, an interface is marked with the ServiceContract attribute. Within such an interface, methods are marked with the OperationContract attribute—and at least one method must be so marked. This opt-in approach means you can hide methods that are defined in an interface but that you decide not to expose in a specific WCF service.

Data contracts are defined in a manner similar to the way service contracts are defined, as shown in Listing 10.2. The DataContract attribute identifies a class (or structure) that contains one or more data elements. As with service contracts, data contracts also use an opt-in approach, as data elements without the DataMember attribute are excluded from the wire format. Those that have the attribute, on the other hand, are included when an instance of the structure is included as either an input parameter or a return value.

# LISTING 10.2: A Data Structure Marked with WCF Attributes

```
[dataContract]
public class Rate
```