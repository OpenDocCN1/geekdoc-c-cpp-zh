```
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

The SmartMeter service described by the App.config file in Listing 10.4 provides two WCF services: SmartMeter.Provider and SmartMeter.Usage. These correspond to the <namespace>.<class> for the implementation of the two services. Each has an associated contract, as defined by IProvider and IUsage.

The IProvider interface (see Listing 10.5) defines a contract for electricity provider information, including the provider name and a short rate table. The interface returns electricity rate information for each provider. We greatly simplified the rate table into something that could be hard-coded in a short piece of code. If you spend any time looking at the rate table for electricity providers, you will understand how complex they can be. Different rates are set for home users, businesses, and industrial concerns. In some places, time of usage can affect the rates. To avoid all of these complexities, these tables have a base rate for usage below a given