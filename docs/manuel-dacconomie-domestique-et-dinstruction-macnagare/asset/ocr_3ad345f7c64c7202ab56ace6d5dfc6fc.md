![](bbox=[0.136, 0.056, 0.672, 0.375])

# FIGURE 3-1 Multidimensional and data mining mode or tabular mode

To create an instance named ASTabular with Analysis Services installed in tabular mode, with the Analysis Services service account as NetworkService, and with contoso\kim_akers as the Analysis Services Administrator account, use the following command:

```
Setup.exe /q /IAcceptSQLServerLicenseTerms /Action=Install /Features=AS /ASSERVINSTANCE=TABULAR /INSTANCENAME=ASTabular /ASSVCACCOUNT=NetworkService /ASSYSADMINACCOUNTS=contoso\kim_akers
```

Although the option isn't available in the dialog box displayed in Figure 3-1, you can also deploy Analysis Services in PowerPivot for SharePoint mode by using the /ASSERVERMODE=POWERPIVOT installation option.

> **MORE INFO INSTALLING ANALYSIS SERVICES**
> You can learn more about installing Analysis Services at http://msdn.microsoft.com/en-us/library/hh231722(SQL.110).aspx.

Analysis Services uses a managed service account when installed by default. You can also configure Analysis Services to use a domain or local user account:

+   If Analysis Services will connect to network resources in the security context of the logon account, create a specific domain user account for use with Analysis Services. You can also use the NetworkService account. When you use this account, the account presents the local computer's credentials to remote servers. To grant access to this account, use the Computer account of the Analysis Server host.