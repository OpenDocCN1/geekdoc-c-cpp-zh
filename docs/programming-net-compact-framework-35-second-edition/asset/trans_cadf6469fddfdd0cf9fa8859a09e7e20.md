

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

描述用量信息如何报告的合同在 IUsage 接口中定义，该接口出现在清单 10.7 中。当今智能电表领域尚未大规模普及，但即将到来。按照当前的规划，电力用户将能够向电力供应商查询其用电详情。目前的一个悬而未决的问题涉及数据的适当粒度。换句话说，智能电表应该每秒采集一个样本，每分钟采集一个样本，还是每分钟采集一个样本，或者每小时采集一个样本？几乎任何方案都比过去有所改进，那时电力公司只需要每月（有时每两个月）采集一个样本即可生成公用事业账单。根据此接口定义，客户可以请求特定日期的用量信息详情。当天的样本数量未指定。推测一天从午夜开始，一直持续到次日凌晨，但当然也可以指定其他开始时间。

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

客户用量数据由 SmartMeter.Usage 的实现提供（参见清单 10.8），包含 24 个数字，每个数字提供客户使用的平均瓦特数。我们选择每小时采集一个样本，并非要暗示这对公用事业公司来说是正确的选择。相反，这是编程书籍中样本的正确选择。为简洁起见，我们的用量信息仅限于三天：2010 年 6 月 1 日至 3 日。我们的示例甚至不验证用户凭据或检查有效的客户 ID。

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

此 WCF 服务中有许多内容可以微调。我们的目标不是定义终极的电力提供商和电力用量接口集，而是创建一个颇具趣味性、可从 Windows Mobile 访问的示例。至少，我们建议您在着手在 Windows Mobile 下创建 WCF 客户端之前，先确保您的服务可以通过 WCF 服务主机访问。

## 10.3 在 Windows Mobile 中创建 WCF 客户端

当您开始处理等式的客户端一侧时，拥有 WCF 的原因变得显而易见。既然有这么多工作已经为您完成，您可以查询所需的任何数据。这为您留出了更多时间来做那些能让用户满意的客户端工作。

需要四个步骤。

- 1. 引用所需的程序集和命名空间。
- 2. 创建 WCF 客户端代理并将代理文件添加到您的 Visual Studio 项目中。
- 3. 创建 WCF 客户端代码。
- 4. 生成并运行。

本章余下内容的重点是详细讲解这四个步骤。

## 10.3.1 WCF 客户端命名空间和程序集

要构建 WCF 客户端，必须从为 Windows Mobile 创建的 Visual Studio 2008 项目开始。由于 WCF 仅在 .NET Compact Framework 的 3.5 版（或更高版本）中受支持，因此您在创建项目时必须指定该版本。如果没有，则必须创建一个新的 Visual Studio 2008 项目并将代码移入该项目。

使用以下代码添加对 System.ServiceModel 和 System.Runtime.Serialization 命名空间的引用：

```
using System.ServiceModel;
using System.Runtime.Serialization;
```

从 Visual Studio 菜单中，选择“项目 | 添加引用”菜单项。如果找不到此菜单项，则必须打开解决方案资源管理器，并确保选中了某个项目项（而不是顶级解决方案项）。在“添加引用”对话框中，将以下两个程序集添加到您的项目中：

- 1. System.ServiceModel.dll
- 2. System.Runtime.Serialization.dll

## 10.3.2 生成 WCF 客户端代理

曾在完整 .NET Framework 中使用过 WCF 支持的程序员可能熟悉服务模型元数据实用工具 (SvcUtil.exe)。此工具生成 WCF 客户端代理代码。您不能将此工具用于 Windows Mobile 客户端，因为它引用了 .NET Compact Framework 中不支持的类。您需要此工具的另一个版本，该版本专为 .NET Compact Framework 创建：NETCFSvcUtil.exe。

截至撰写本文时，元数据实用工具的特殊版本未随 Visual Studio 2008 一起提供。因此，您的下一项任务是查找并安装元数据实用工具。它包含在 .NET Compact Framework 3.5 的 Power Toys 中，位于 Microsoft 公司网站上。使用您喜欢的互联网搜索引擎查找安装包；下载并将该包安装到您的开发系统上。我们只需要一个文件：NETCFSvcUtil.exe。

这是一个基于字符的工具，在命令提示符窗口中运行。运行此工具的最简单方法是为每个基地址指定 URI。对于我们示例中提供的两个服务，我们运行以下命令：

```
C> NETCFSvcUtil.exe http://10.0.0.10:8731/SmartMeter/Provider
```

