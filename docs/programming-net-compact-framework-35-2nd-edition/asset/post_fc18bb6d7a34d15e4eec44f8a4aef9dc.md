
![](img/bf92d391bea708e23aaa0fb3cdafba5b_564_0.png)

FIGURE 10.1: The WCF Test Client Running the Default WCF Service Library

changes are validated by the build tools, which are focused on language and type consistency rather than runtime issues. It is quite possible to create a WCF service that builds correctly, but because of configuration problems is not able to load. When a load problem does occur, the WCF Service Host utility lets you know about error conditions and other detectable problems. But what about services and interfaces that you expect to see that do not appear? By using this tool to test every single change that is made, you assure yourself that you are never more than one or two Undos away from working code.

## 10.2.2 Making a Windows Mobile-Compatible WCF Service

When Visual Studio provides its auto-generated WCF service library, it creates code for the full desktop framework. To be compatible with the .NET Compact Framework we must remove any incompatibilities; and it just so happens that one—and only one—incompatibility exists. The auto-generated service uses a binding, wsHttpBinding, that is not supported by the .NET Compact Framework. By changing the binding to basicHttpBinding in the file App.config (see Listing 10.3), we enable the WCF service to be accessed from a Windows Mobile client.

The App.config file is an application configuration file, with which you may already be familiar. It is an XML file, full of the angle brackets and well-formed markup that XML fans have grown to know and love. Within the outermost <configuration> block, the auto-generated sample provides a <system.serviceModel> block for WCF service configuration details.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_565_0.png)

Figure 10.2: WCF Service Configuration Editor

There are at least two ways to modify the App.config file. Since the file contains XML, it can be edited with any text editor. In addition, Visual Studio provides a special editor: the WCF Service Configuration Editor, which you can run from the Visual Studio Tools menu. Figure 10.2 shows the WCF Service Configuration Editor changing the service binding.

The App.config file is optional because WCF services are entirely configurable in code. If you choose to take this route, you create a problem for yourself because even the smallest change requires source code changes and the resulting need to rebuild and redeploy your binaries. The architects of WCF designed the system to support both code configurations and config file configurations. Config files allow WCF services to be field-tweaked to meet site-specific requirements. In most cases, config file changes take precedence over code configuration changes; the one exception, for security settings, allows developers to hard-code the minimum security settings for a WCF service.

## 10.2.3 Setting the Host Address

Another change is needed to the auto-generated WCF service. This time, network addressability is the issue and not fixing an incompatibility. The auto-generated App.config file has a host address with http://localhost. The network stack resolves this address to an IP address of 127.0.0.1, which is the Internet host loopback address.

The loopback address makes a lot of sense for an auto-generated service sample. It is particularly convenient when a developer plans to run both client and service on the same host machine, because no service configuration change is needed. Eventually, of course, the host address must be updated because the main point of WCF is to enable network communication between client and server systems.

The loopback address makes less sense for a Windows Mobile developer because client and host can never run on the same system. Even when testing your code on an emulator, the emulator is physically running on your host but from a network point of view is logically separate. A network-enabled emulator has a network address that is different from the host system on which it is running. To allow another network machine to access the WCF service, the configuration file needs an address other than the loopback address.

The solution is plain: Each device needs a unique network address. For LANs, which are the typical development environment, we use a hard-coded IP address (10.0.0.100) plus subnet mask (255.255.255.0). Internet-deployed services need an address that can be resolved correctly by the DNS servers. (Listing 10.3 shows the auto-generated App.config file; the two items needing to be changed are highlighted in bold text.) See the sidebar Setting Up No-Network Hosts for tips on enabling networks when no LAN or WAN is available (e.g., on a plane or when giving a demo at a trade show or locked-down security sites such as the Microsoft main campus).

## Setting Up No-Network Hosts

There are times when you need a network but lack a network. For example, in an airplane (as a passenger, presumably) you want to debug a WCF service. Another scenario is for a demo to an audience, maybe your boss to justify your job; maybe to a user group.^a As you start, you discover you have no network—what to do? Here is one approach. Continues

a. Maybe even WE-DIG, the Windows Embedded Developers Interest Group (www.we-dig.org).

Add the Microsoft Loopback Adapter on your desktop system to simulate a network adapter. From the Control Panel, run the Add Hardware Wizard. Do not let the wizard perform any auto-detections since there is nothing to detect. Instead, manually select the hardware. For the manufacturer, choose Microsoft and select Microsoft Loopback Adapter.

Next, set the loopback adapter's IP address. We use an IP address of 10.0.0.10 with a subnet mask of 255.255.255.0 in this chapter's sample WCF service. With the host side ready, you next prepare your device. We often use the emulator when teaching a class going through a demo.

The best way to connect with the emulator is through a high-speed memory channel known as DMA (short for direct-memory access). If you do not already have it installed, you may need to download and install Microsoft Virtual PC 2007. Among its other features, this product installs the network support that is needed to connect to the emulator.

We establish a connection to the emulator by using ActiveSync on Windows XP (Windows Mobile Device Center—WMDC—on Windows Vista and later). In the Connection Settings dialog, set the value for “Allow connections to one of the following” to DMA. Note that only one device can be connected to ActiveSync, so if you have another device—whether emulator or physical device—you must detach that device before connecting to the emulator.

To establish a connection to the emulator, you use the Device Emulator Manager. You can start this tool from the Tools menu in Visual Studio 2008. From within the Device Emulator Manager, select your target emulator (e.g., Windows Mobile 6 Professional Emulator) and then select Cradle. You should see the status within ActiveSync/WMDC change to show that the emulator is connected.

## LISTING 10.3: App.config Holding WCF Configuration Details

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.web>
<compilation debug="true" />
</system.web>
<!-- If deploying the service library project, the content
of the config file must be added to the host's app.config
file. System.Configuration does not support config files
for libraries. -->
<system.serviceModel>
<services>
<service name="SmartMeter.Service1"
    behaviorConfiguration="SmartMeter.Service1Behavior">
    <host>
        <baseAddresses>
            <add baseAddress =
                "http://localhost:8731/SmartMeter/Service1/" />
        </baseAddresses>
    </host>
<!-- Service Endpoints -->
<!-- Unless fully qualified, address is relative to base
     address supplied above -->
<endpoint address = ""
    binding="wsHttpBinding"
    contract="SmartMeter.IService1">
<!-- Upon deployment, the following identity element
should be removed or replaced to reflect the
identity under which the deployed service runs.
If removed, WCF will infer an appropriate identity
automatically. -->
<identity>
    <dns value="localhost"/>
</identity>
</endpoint>
<!-- Metadata Endpoints -->
<!-- The Metadata Exchange endpoint is used by the
     service to describe itself to clients. -->
<!-- This endpoint does not use a secure binding and
should be secured or removed for deployment -->
<endpoint address="mex" binding="mexHttpBinding"
    contract="IMetadataExchange"/>
</service>
</services>
<behaviors>
    <serviceBehaviors>
        <serviceBehavior name="SmartMeter.Service1Behavior">
<!-- To avoid disclosing metadata information,
     set the value below to false and remove the
     metadata endpoint above before deployment -->
<serviceMetadata httpGetEnabled="True" />
<!-- To receive exception details in faults for
     debugging purposes, set the value below to
     true. Set to false before deployment to
     avoid disclosing exception information -->
<serviceDebug includeExceptionDetailInFaults="False" />
</serviceBehavior>
</serviceBehaviors>
</behaviors>
```
