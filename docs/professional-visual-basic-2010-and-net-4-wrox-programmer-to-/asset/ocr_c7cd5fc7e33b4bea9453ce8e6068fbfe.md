Stsadm utility has been around for several versions of SharePoint and will be familiar to those who have done SharePoint development in the past. However, it won’t be long before the PowerShell cmdlets become the standard for command-line administration of SharePoint (just as PowerShell is becoming the standard administration tool for other Microsoft server products); thus, examples in this chapter will use them in favor of the other options.

To create the site collection and its root site, select All Programs  Microsoft SharePoint 2010 Products  SharePoint 2010 Management Shell from the Start menu. When the command window opens, enter the following command, replacing the placeholder with your full user name (see Figure 24-1):

```
New-SPSite http://localhost/sites/demo -Name "Demo" -OwnerAlias "<Machine Name>\<User Name>" -Template "STS#0"
```

![](bbox=[0.1, 0.26, 0.7, 0.43])

# FIGURE 24-1

For more information on this or any of the other available PowerShell cmdlets, use the Get-Help command—for example:

```
Get-Help New-SPSite
```

You should now be able to navigate to http://localhost/sites/demo and see a page similar to that shown in Figure 24-2.

![](bbox=[0.09, 0.57, 0.72, 0.93])

# FIGURE 24-2