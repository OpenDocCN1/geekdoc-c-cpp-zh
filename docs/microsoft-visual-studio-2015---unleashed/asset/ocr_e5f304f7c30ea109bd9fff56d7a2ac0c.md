![](bbox=[0.29, 0.07, 0.7, 0.41])

FIGURE 12.17 An existing Visual Studio web application without a publishing profile.

To get started, you simply right-click the application in Solution Explorer and choose Publish. This brings up the Publish Web Wizard, as shown in Figure 12.11. However, in this case, there is no default publishing profile. Instead, you are required to select one of the publish targets listed in the dialog (or use the Import option).

Suppose for this example that you want to publish to a VM. You would then select Microsoft Azure Virtual Machines under the More Options section in Figure 12.11. This brings up the dialog shown in Figure 12.18. Here you can create a new VM or select an existing one tied to your Azure account and related subscriptions. Note that you can also use Server Explorer to create new VMs. This process will walk you through a more in-depth wizard.

![](bbox=[0.2, 0.66, 0.8, 0.85])

FIGURE 12.18 Select the Azure VM for the publishing profile.

You then continue walking through the Publish Web Wizard to build your publishing profile. For example, Figure 12.19 shows setting the connection