
2. On the Targets tab of the iSCSI Initiator properties, enter the IP address or FQDN of the iSCSI target and click Quick Connect. Verify that the discovered target is correct, as shown in Figure 8-4, and click Done.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_357_0.png)

FIGURE 8-4 Discovered target

3. On the Volumes And Devices tab, click Auto Configure and then click OK.

4. Verify that the volumes are available to be brought online and formatted in the Disk Management node of the Server Manager console.

> **MORE INFO BEFORE DEPLOYING A FAILOVER CLUSTER INSTANCE**
> You can learn more about the steps you must take before deploying a SQL Server failover cluster instance at http://msdn.microsoft.com/en-us/library/ms189910(SQL.110).aspx.

## Creating a Windows Server 2008 R2 Failover Cluster

The first step in creating a Windows Server 2008 R2 failover cluster to host a SQL Server 2012 failover cluster is to install the Failover Clustering feature. You can do this through the Server Manager console, as shown in Figure 8-5, or by using the following Windows PowerShell command when the ServerManager module is loaded:

```
Add-WindowsFeature Failover-Clustering
```

![](img/05f0b38c2e0ae151aa45ed17b07ef887_358_0.png)

FIGURE 8-5 Installing the Failover Clustering feature

To configure a failover cluster, perform the following steps:

- 1. When you have connected each potential node to the shared storage device and installed the Failover Clustering feature, open the Failover Cluster Manager from the Administrative Tools menu.
- 2. In the Failover Cluster Manager console, click Create A Cluster in the Actions menu.
- 3. On the Select Servers page, shown in Figure 8-6, enter the names of the nodes that will participate in the cluster.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_358_1.png)

FIGURE 8-6 Selecting cluster nodes

- 4. Choose whether to perform validation tests.

> **MORE INFO VALIDATION TESTS**
> Although validation tests are necessary only if you want Microsoft to support the cluster configuration, you should use the tests to identify any potential deviation from best practice.

- 5. On the Access Point For Administering The Cluster page, enter a name and IP address of the cluster, as shown in Figure 8-7.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_359_0.png)

FIGURE 8-7 Cluster administration point

- 6. On the Confirmation page, verify the settings and click Next to have the wizard create the cluster.

- **Quick Check**
  - Which editions of SQL Server 2012 support more than two-node failover clusters?

- **Quick Check Answer**
  - Only SQL Server 2012 Enterprise edition supports more than two-node failover clusters.

## Installing a SQL Server Failover Cluster

Installing a SQL Server failover cluster involves performing two installation steps from SQL Server Installation Center. You must first run the Advanced Cluster Preparation Wizard. When this first wizard is complete, you must then run the Advanced Cluster Completion Wizard. You might need to restart the host server between running the first and the second wizards.

If you want to support protocol encryption on a failover cluster instance, you must install a certificate that uses the instance name as a fully qualified domain name on each of the nodes that will host the failover cluster instance prior to running the Advanced Cluster Preparation Wizard.

To prepare a SQL Server failover cluster, perform the following steps:

- 1. Ensure that the Microsoft .NET Framework 3.5.1 feature is installed.
- 2. On the first node in the cluster, run setup.exe from the installation media.
- 3. In the Advanced area of SQL Server Installation Center, shown in Figure 8-8, click Advanced Cluster Preparation.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_360_0.png)

FIGURE 8-8 Advanced cluster preparation

- 4. On the Product Key page, enter the product key or specify that you use the Evaluation edition. On the License Terms page, select I Accept The License Terms, install any necessary updates, and review the Setup Support Rules warnings.
- 5. On the Feature Selection page, choose which SQL Server features you want to install on the failover cluster.
- 6. On the Instance Configuration page, choose the properties of the instance.
- 7. Review the Disk Space Requirements.
- 8. On the Server Configuration page, specify a specially configured domain account to be used for the Service Accounts.
- 9. Review the Error Reporting page.
- 10. On the Ready To Install page, shown in Figure 8-9, click Install.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_361_0.png)

FIGURE 8-9 Preparing failover cluster installation

- 11. When the process completes, you might need to restart the server.
- 12. Repeat this process on each node that will participate in the cluster.

## Complete the Installation

When you have completed the advanced cluster preparation process on each node that will participate in the failover cluster, return to the cluster node that has ownership of the shared disk and perform the following steps:

- 1. On the Advanced page of SQL Server Installation Center, click Advanced Cluster Completion. After the setup support rules have run, click OK and then click Next.
- 2. On the Cluster Node Configuration page, shown in Figure 8-10, specify the SQL Server Instance Name and the SQL Server Network Name that will identify the failover cluster on the network. This network name must be different from any preexisting cluster resource name. Click Next.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_362_0.png)

FIGURE 8-10 Cluster node configuration

- 3. On the Cluster Resource Group page, enter a new name for a new Cluster Resource Group.
- 4. On the Cluster Disk Selection page, shown in Figure 8-11, specify the disk that will be used as the default drive for databases.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_362_1.png)

FIGURE 8-11 Cluster disk selection

- 5. On the Cluster Network Configuration page, specify an IP address for the cluster resource.
- 6. On the Server Configuration page, verify that the correct collation is set and then click Next.
- 7. On the Database Engine Configuration page, specify Authentication Mode and the SQL Server administrator.
- 8. On the Ready To Install page, shown in Figure 8-12, verify the configuration settings and then click Install.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_363_0.png)

FIGURE 8-12 Final cluster configuration

You must run the Advanced Cluster Completion Wizard only once because this configures all the nodes that you prepared by using the Advanced Cluster Preparation Wizard.

> **MORE INFO SQL SERVER FAILOVER CLUSTER INSTALLATION**
> You can learn more about the specifics of SQL Server failover cluster instance deployment at http://msdn.microsoft.com/en-us/library/hh231721(SQL.110).aspx.

## Multi-Subnet Failover Clustering

Multi-subnet failover clustering is a special configuration where each node in the failover cluster is located on a different TCP/IP subnet. A multi-subnet failover cluster does not use shared storage. When configuring a multi-subnet failover cluster, you must use another solution to replicate data between the instances on separate subnets.

> **NOTE STRETCH CLUSTERS**
> Stretch cluster is a term for a geographically dispersed cluster.

Multi-subnet failover clustering is supported only in production environments in SQL Server 2012 Enterprise edition and Windows Server 2008 R2 Enterprise or Datacenter editions. You cannot deploy multi-subnet failover clustering if the host operating system is running Windows Server 2008. When running the Create A New SQL Server Failover Cluster (Setup) Wizard while configuring a multi-subnet failover cluster, you must ensure that the IP address resource dependency is set to OR.

You can deploy stand-alone instances on servers that also host multi-subnet failover cluster instances. One of the challenges of this configuration is ensuring that communication occurs seamlessly and that no conflicts occur between the multi-subnet failover cluster instance and any stand-alone instances installed on the same host. You can minimize the chance of a conflict occurring by configuring stand-alone instances to use non-default fixed ports and leaving the multi-subnet failover cluster instance to use port 1433.

> **MORE INFO MULTI-SUBNET FAILOVER CLUSTERING**
> You can learn more about multi-subnet failover clustering at http://msdn.microsoft.com/en-us/library/ff878216.aspx.

## Performing Manual Failover

You can use the Failover Cluster Manager to perform failover of the cluster resource from one node to another. For example, to perform failover of the SQLCRG resource from SQL-C to SQL-D, perform the following steps:

- 1. Open Failover Cluster Manager from the Administrative Tools menu.
- 2. Click the SQLCRG node. On the Actions pane, click Move This Service Or Application To Another Node and then click Move To Node SQL-D.
- 3. In the Please Confirm Action dialog box, shown in Figure 8-13, click Move SQLCRG To SQL-D.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_364_0.png)

FIGURE 8-13 Moving the cluster resource
