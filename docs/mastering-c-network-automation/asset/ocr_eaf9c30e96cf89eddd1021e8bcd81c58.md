# # Configure ENA for VPC

Elastic Network Adapter (ENA) is a network interface that provides enhanced networking performance on Amazon EC2 instances. ENA is designed to deliver higher networking performance for larger workloads such as High Performance Computing (HPC), machine learning, and data analytics. By default, ENA is enabled on supported Amazon EC2 instances.

To configure ENA for a VPC, you need to follow the steps below:

Choose an Amazon EC2 instance that supports ENA. You can check the instance type compatibility for ENA on the AWS documentation.

Launch the Amazon EC2 instance with the appropriate Amazon Machine Image (AMI) that has the ENA driver installed. Amazon Linux 2, Ubuntu 14.04, 16.04, 18.04, and 20.04, and Microsoft Windows Server 2016 and 2019 AMIs are preconfigured with the ENA driver.

Verify that the ENA driver is installed on the instance. To do this, run the following command:

```
modinfo ena
```

This command will display information about the installed ENA driver.

Attach an Elastic Network Interface (ENI) to the instance, if required.

Configure the ENA interface on the instance by modifying the instance configuration file. The configuration file location may vary depending on the operating system used. For example, for Amazon Linux 2, the configuration file is located at /etc/sysconfig/network-scripts/ifcfg-eth0.

Modify the configuration file to include the following lines:

```
DEVICE=eth0
BOOTPROTO=dhcp
ONBOOT=yes
```