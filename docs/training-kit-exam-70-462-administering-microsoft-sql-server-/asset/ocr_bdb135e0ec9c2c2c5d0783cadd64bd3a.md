+   11. On the Additional Domain Controller Options page, ensure that the DNS Server option is selected and then click Next. When presented with the warning that the delegation for the DNS server cannot be created, click Yes when asked whether you want to continue.
+   12. Accept the default settings for the Database, Log Files, and SYSVOL locations and click Next.
+   13. In the Directory Services Restore Mode Administrator Password dialog box, enter the password Pa$$w0rd twice, and then click Next.
+   14. On the Summary page, click Next to begin the installation of Active Directory Domain Services (AD DS) on computer DC. When the wizard completes, click Finish. When prompted, click Restart Now to reboot computer DC.

# Prepare AD DS

+   1. Log on to server DC, using the Administrator account.
+   2. Using Active Directory Users And Computers, create a user account named Kim_Akers in the Users container and assign the account the password Pa$$w0rd. Configure the password to never expire. Add this user account to the Enterprise Admins, Domain Admins, and Schema Admins groups.
+   3. Open the DNS console and create a primary reverse lookup zone for the subnet 10.10.10.x. Ensure that the zone is stored inside AD DS and is replicated to all DNS servers running on domain controllers in the forest.

# Prepare a Member Server and Join It to the Domain

+   1. Ensure that computer DC is turned on and connected to the network or virtual network to which the second computer is connected.
+   2. Log on to the second computer on which you have installed Windows Server 2008 R2 with Service Pack 1, using the Administrator account and the password Pa$$w0rd.
+   3. Open an elevated command prompt and issue the following commands:
+   Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.20
+   Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary
+   4. Enter the following command:
+   netdom renamecomputer %computername% /newname:SQL-A
+   5. Restart the computer and then log on again, using the Administrator account.