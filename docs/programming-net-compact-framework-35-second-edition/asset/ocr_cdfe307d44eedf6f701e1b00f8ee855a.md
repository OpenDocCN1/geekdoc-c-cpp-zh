threshold and a secondary rate once that threshold has been passed. This one feature is common to many rate tables we reviewed.

# LISTING 10.5: IProvider.cs: Electricity Provider Interface

```
using System;
using System.Runtime.Serialization;
using System.ServiceModel;

namespace SmartMeter
{
    [ServiceContract]
    public interface IProvider
    {
        [OperationContract]
        string[] GetAllProviderCodes();

        [OperationContract]
        string GetProviderName(string strProviderCode);

        [OperationContract]
        Rate GetProviderRate(string strProviderCode,
            DateTime dtWhen);
    }

    [DataContract]
    public class Rate
    {
        [DataMember] public Single BaseRate;
        [DataMember] public Int32 OveruseThreshold;
        [DataMember] public Single OveruseRate;
    }
}
```

Our implementation for this interface is the SmartMeter.Provider class, which appears in Listing 10.6. We include provider information for four electricity providers located on the West Coast of the United States. The six-digit coding scheme shown here is easily adequate to enable a database for all of the public electric utilities in the United States. To scale properly, however, we would probably use a database for the thousands of actual electric companies.

# LISTING 10.6: Provider.cs: Electricity Provider Implementation

```
using System;
using System.Runtime.Serialization;
using System.ServiceModel;
```