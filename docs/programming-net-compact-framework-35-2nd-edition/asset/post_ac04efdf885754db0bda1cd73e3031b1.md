
```xml
</behaviors>
</system.serviceModel>
</configuration>
```

The auto-generated WCF service is a good learning tool. It provides a working WCF service library and helps get you started with the various tools that support WCF service development. Eventually, you will need to modify the starting point to create a service that actually does what you want it to do. We have such a sample in the next section.

## 10.2.4 SmartMeter: A Sample WCF Service

Our sample WCF service is called SmartMeter. This service enables customers to download electricity usage data such as might be collected by a smart electrical meter. With today's environmental concerns and related worries around “peak oil,” a “smart grid” provides a partial solution by adding a digital information system in parallel to the analog electricity distribution system. Among its other problems, the old electrical system cannot even detect power outages except when customers report those outages by notifying the electric company.

One small part of making the electrical system smarter involves collecting electricity usage data for individual customers and then providing that data back to the customers. Real-time usage data can help customers become aware of how individual actions affect their electricity consumption. Our sample shows how a WCF service could provide historical usage information for individual customers. A service such as this could be deployed on a central server, by an individual electric company. Alternatively, the service could be operated for several electric companies in “the cloud” running a server-side system, such as Windows Azure (Microsoft’s cloud operating system).

However such a service is ultimately deployed, we built our service on the assumption that a single WCF service could provide usage information for customers from several electric companies. This assumption gave us the motivation to show how multiple service contracts might be made available from a single WCF service. To understand any WCF service code, it helps to start by studying the configuration file; the one for our sample appears in Listing 10.4.

## LISTING 10.4: App.config: SmartMeter Application Configuration File

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.web>
<compilation debug="true" />
</system.web>
<!-- When deploying the service library project, the content
of the config file must be added to the host's app.config
file. System.Configuration does not support config files
for libraries. -->
<system.serviceModel>
<services>
<service name="SmartMeter.Provider"
behaviorConfiguration="SmartMeter.ProviderBehavior">
<host>
<baseAddresses>
<add baseAddress =
"http://10.0.0.10:8731/SmartMeter/Provider" />
</baseAddresses>
</host>
<!-- Service Endpoints -->
<!-- Unless fully qualified, address is relative to
base address supplied above -->
<endpoint address=""
binding="basicHttpBinding"
contract="SmartMeter.IProvider" />
<!--
Upon deployment, the following identity element
should be removed or replaced.
-->
<endpoint address="mex"
binding="mexHttpBinding"
contract="IMetadataExchange" />
</service>
<service name="SmartMeter.Usage"
behaviorConfiguration="SmartMeter.UsageBehavior">
<host>
<baseAddresses>
<add baseAddress =
"http://10.0.0.10:8731/SmartMeter/Usage" />
</baseAddresses>
</host>
<!-- Service Endpoints -->
<!-- Unless fully qualified, address is relative to
base address supplied above -->
<endpoint address=""
binding="basicHttpBinding"
contract="SmartMeter.IUsage" />
<!--
Upon deployment, the following identity element
should be removed or replaced.
-->
<endpoint address="mex"
binding="mexHttpBinding"
contract="IMetadataExchange"/>
</service>
</services>
<behaviors>
<serviceBehaviors>
<behavior name="SmartMeter.ProviderBehavior">
<!-- To avoid disclosing metadata information,
set the value below to false and remove the metadata
endpoint above before deployment -->
<serviceMetadata httpGetEnabled="True" />
<!-- To receive exception details in faults for
debugging purposes, set the value below to true.
Set to false before deployment to avoid disclosing
exception information -->
<serviceDebug includeExceptionDetailInFaults="False" />
</behavior>
<behavior name="SmartMeter.UsageBehavior">
<!-- To avoid disclosing metadata information,
set the value below to false and remove the metadata
endpoint above before deployment -->
<serviceMetadata httpGetEnabled="True" />
<!-- To receive exception details in faults for
debugging purposes, set the value below to true.
Set to false before deployment to avoid disclosing
exception information -->
<serviceDebug includeExceptionDetailInFaults="False" />
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

The SmartMeter service described by the App.config file in Listing 10.4 provides two WCF services: SmartMeter.Provider and SmartMeter.Usage. These correspond to the `<namespace>.<class>` for the implementation of the two services. Each has an associated contract, as defined by IProvider and IUsage.

The IProvider interface (see Listing 10.5) defines a contract for electricity provider information, including the provider name and a short rate table. The interface returns electricity rate information for each provider. We greatly simplified the rate table into something that could be hard-coded in a short piece of code. If you spend any time looking at the rate table for electricity providers, you will understand how complex they can be. Different rates are set for home users, businesses, and industrial concerns. In some places, time of usage can affect the rates. To avoid all of these complexities, these tables have a base rate for usage below a given threshold and a secondary rate once that threshold has been passed. This one feature is common to many rate tables we reviewed.

## LISTING 10.5: IProvider.cs: Electricity Provider Interface

```csharp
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

## LISTING 10.6: Provider.cs: Electricity Provider Implementation

```csharp
using System;
using System.Runtime.Serialization;
using System.ServiceModel;

namespace SmartMeter
{
    public class Provider : IProvider
    {
        public string[] GetAllProviderCodes()
        {
            string[] astr = new string[4];
            astr[0] = "SCL081";
            astr[1] = "PSE081";
            astr[2] = "PGE601";
            astr[3] = "PGE602";
            return astr;
        }
        public string GetProviderName(string strProviderCode)
        {
            string strRet = "Unknown Provider";
            // Parameter test - trap the empty string
            if (strProviderCode == null)
            return strRet;
            // Select from hard-coded list.
            string strCode = strProviderCode.ToUpper();
            if (strCode == "SCL081")
            strRet = "Seattle City Light";
            if (strCode == "PSE081")
            strRet = "Puget Sound Energy";
            if (strCode == "PGE601")
            strRet = "Pacific Gas & Electric";
            if (strCode == "PGE602")
            strRet = "Portland General Electric";
            return strRet;
        }
        public Rate GetProviderRate(string strProviderCode, DateTime dtWhen)
        {
            var r = new Rate();
            switch (strProviderCode)
            {
            case "SCL081": // Seattle City Light
            r.BaseRate = .0376F;
            r.OveruseThreshold = 10;
            r.OveruseRate = 0.0973F;
            break;
            case "PSE081": // Puget Sound Energy
            r.BaseRate = .084772F;
```
