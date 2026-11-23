

namespace SmartMeter
{
    public class Provider : IProvider
    {
        public string[] GetAllProviderCodes()
        {
            string[] astr = new string[4];
            astr[0] = "SCL001";
            astr[1] = "PSE001";
            astr[2] = "PGE001";
            astr[3] = "PGE002";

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
            if (strCode == "SCL001")
                strRet = "Seattle City Light";
            if (strCode == "PSE001")
                strRet = "Puget Sound Energy";
            if (strCode == "PGE001")
                strRet = "Pacific Gas & Electric";
            if (strCode == "PGE002")
                strRet = "Portland General Electric";

            return strRet;
        }

        public Rate GetProviderRate(string strProviderCode, DateTime dtWhen)
        {
            var r = new Rate();
            switch (strProviderCode)
            {
                case "SCL001": // Seattle City Light
                    r.BaseRate = .0376F;
                    r.OveruseThreshold = 10;
                    r.OveruseRate = .08973F;
                    break;

                case "PSE001": // Puget Sound Energy
                    r.BaseRate = .084772F;
                    r.OveruseThreshold = 20;
                    r.OveruseRate = 0.102581f;
                    break;

                case "PGE001": // Pacific Gas & Electric
                    r.BaseRate = .11921f;
                    r.OveruseThreshold = 30;
                    r.OveruseRate = 0.17102f;
                    break;

                case "PGE002": // Portland General Electric
                    // Peak rates are 3pm - 8pm
                    if (dtWhen.Hour > 15 && dtWhen.Hour < 20)
                    {
                        r.BaseRate = .12155F; // On-Peak
                    }
                    // Mid-Peak rates are 6am - 3pm, and 8pm - 10pm
                    else if ((dtWhen.Hour > 6 && dtWhen.Hour < 15) ||
                        dtWhen.Hour > 20 && dtWhen.Hour < 22)
                    {
                        r.BaseRate = .06899F; // Mid-Peak
                    }
                    // Off-Peak rates are 10pm until 6am
                    else
                        r.BaseRate = .04052F; // Off-Peak
                    r.OveruseThreshold = 0;
                    r.OveruseRate = r.BaseRate;
                    break;
            }
            return r;
        }
    }
}

The contract that describes how usage information gets reported is defined in the IUsage interface, which appears in Listing 10.7. The world of smart electrical metering does not exist on a large scale today, but it's coming. As it is currently being planned, electricity users will be able to ask electricity providers for details on their power usage. An open question at this time involves the right granularity for the data. In other words, should the smart meters collect one sample every second, one sample every minute, or one sample every minute, or one sample every hour? Almost anything is an improvement over what came before, when the electric companies needed only one sample every month (or sometimes every two months) to generate a utility bill. As defined in this interface, the customer can request details about usage information for a given day. The number of samples for that day is not specified. Presumably the day starts at midnight and runs through the following midnight, but another start time could certainly be specified.

## LISTING 10.7: IUsage.cs: Customer Usage Interface

```
using System;
using System.Runtime.Serialization;
using System.ServiceModel;

namespace SmartMeter
{
    [ServiceContract]
    public interface IUsage
    {
        [OperationContract]
        DailyUsage GetDailyUsage(string strCustID,
                                 DateTime dtUsage);
    }

    [DataContract]
    public class DailyUsage
    {
        [DataMember] public bool bValid;
        [DataMember] public DateTime dtDay;
        [DataMember] public Int32[] kWh;
    }
}
```

Customer usage data, as provided by the implementation of SmartMeter.Usage (see Listing 10.8), consists of 24 numbers with one number providing the average watts used by the customer. Our choice of one sample every hour is not meant to imply that this is the right choice for a utility. It is, instead, the right choice for a sample in a programming book. In the interest of brevity, our usage information is limited to three days: June 1–3, 2010. Our sample does not even validate user credentials or check for a valid customer ID.

## LISTING 10.8: Usage.cs: Customer Usage Implementation

```
using System;
using System.Runtime.Serialization;
using System.ServiceModel;

namespace SmartMeter
{
    public class Usage : IUsage
    {
    public DailyUsage GetDailyUsage(string strCustID,
    DateTime dtUsage)
    {
        var u = new DailyUsage();
        u.bValid = false;

        if (dtUsage == new DateTime(2010, 06, 01))
        {
            u.kWh = new Int32[24];
            u.bValid = true;
            u.kWh[0] = 925; u.kWh[1] = 1027;
            u.kWh[2] = 894; u.kWh[3] = 966;
            u.kWh[4] = 985; u.kWh[5] = 1076;
            u.kWh[6] = 1421; u.kWh[7] = 1956;
            u.kWh[8] = 2154; u.kWh[9] = 2475;
            u.kWh[10] = 1273; u.kWh[11] = 1395;
            u.kWh[12] = 1211; u.kWh[13] = 1478;
            u.kWh[14] = 1326; u.kWh[15] = 1246;
            u.kWh[16] = 1173; u.kWh[17] = 1442;
            u.kWh[18] = 2242; u.kWh[19] = 2481;
            u.kWh[20] = 1984; u.kWh[21] = 1404;
            u.kWh[22] = 1265; u.kWh[23] = 981;
            u.bValid = true;
        }
        else if (dtUsage == new DateTime(2010, 06, 02))
        {
            u.kWh = new Int32[24];
            u.bValid = true;
            u.kWh[0] = 959; u.kWh[1] = 982;
            u.kWh[2] = 858; u.kWh[3] = 901;
            u.kWh[4] = 905; u.kWh[5] = 926;
            u.kWh[6] = 1522; u.kWh[7] = 1806;
            u.kWh[8] = 1545; u.kWh[9] = 1401;
            u.kWh[10] = 1161; u.kWh[11] = 1251;
            u.kWh[12] = 1071; u.kWh[13] = 1278;
            u.kWh[14] = 1210; u.kWh[15] = 1204;
            u.kWh[16] = 1137; u.kWh[17] = 1671;
            u.kWh[18] = 1961; u.kWh[19] = 2251;
            u.kWh[20] = 2101; u.kWh[21] = 1541;
            u.kWh[22] = 1306; u.kWh[23] = 1211;
        }
        else if (dtUsage == new DateTime(2010, 06, 03))
        {
            u.kWh = new Int32[24];
            u.bValid = true;
            u.kWh[0] = 1185; u.kWh[1] = 1075;
            u.kWh[2] = 1211; u.kWh[3] = 1143;
            u.kWh[4] = 1168; u.kWh[5] = 1209;
            u.kWh[6] = 1741; u.kWh[7] = 1948;
            u.kWh[8] = 1631; u.kWh[9] = 1539;
            u.kWh[10] = 1271; u.kWh[11] = 1281;
            u.kWh[12] = 1141; u.kWh[13] = 1048;
            u.kWh[14] = 1150; u.kWh[15] = 1174;
            u.kWh[16] = 1217; u.kWh[17] = 1421;
            u.kWh[18] = 1751; u.kWh[19] = 2101;
            u.kWh[20] = 2424; u.kWh[21] = 2536;
            u.kWh[22] = 1763; u.kWh[23] = 1439;
        }
        return u;
    }
}
```

A lot of things can be fine-tuned in this WCF service. Our aim was not to define the ultimate set of electricity provider and electricity usage interfaces but rather to create an example that was somewhat interesting that could be accessed from Windows Mobile. At a minimum, we suggest that you make sure your service can be accessed from the WCF Service Host before you proceed with the creation of a WCF client under Windows Mobile.

## 10.3 Creating a WCF Client in Windows Mobile

The reason for having WCF becomes readily apparent when you start to work on the client side of the equation. With so much work already done for you, you can query whatever data is needed. This leaves more time to do client-side things that make your users happy.

Four steps are required.

- 1. Reference required assemblies and namespaces.
- 2. Create the WCF client proxy and add the proxy files to your Visual Studio project.
- 3. Create WCF client code.
- 4. Build and run.

Working through the details of these four steps is the focus of the rest of this chapter.

## 10.3.1 WCF Client Namespaces and Assemblies

To build a WCF client, you must start with a Visual Studio 2008 project that you create for Windows Mobile. Because WCF is supported only in Version 3.5 (or later) of the .NET Compact Framework, you must have specified that version when you created your project. If you did not, you must create a new Visual Studio 2008 project and move your code into the project.

Add a reference to the System.ServiceModel and System.Runtime.Serialization namespaces with code as follows:

```
using System.ServiceModel;
using System.Runtime.Serialization;
```

From the Visual Studio menu, select the Project | Add Reference menu item. If you do not find this menu item, you must open the Solution Explorer and make sure a project item is selected (and that the top-level solution item is not selected). From the Add Reference dialog, add the following two assemblies to your project:

- 1. System.ServiceModel.dll
- 2. System.Runtime.Serialization.dll

## 10.3.2 Generating the WCF Client Proxy

Programmers who have worked with WCF support in the full .NET Framework may be familiar with the Service Model Metadata Utility (SvcUtil.exe). This tool generates the WCF client proxy code. You cannot use this tool for Windows Mobile clients, because it references classes that are not supported in the .NET Compact Framework. You need another version of this tool, created especially for the .NET Compact Framework: NETCFSvcUtil.exe.

As of this writing, the special version of the metadata utility does not ship with Visual Studio 2008. Your next task, then, is to locate and install the metadata utility. It is included in the Power Toys for .NET Compact Framework 3.5 and is located on the Microsoft corporate Web site. Use your favorite Internet search engine to locate the install package; download and install the package to your development system. We need only one file: NETCFSvcUtil.exe.

This is a character-based tool, which you run inside a command prompt window. The simplest way to run this tool is to specify the URI for each base address. For the two services provided in our sample, we run the following commands:

```
C> NETCFSvcUtil.exe http://10.0.0.10:8731/SmartMeter/Provider
```

