```
01 error_status_t_RemoteActivation(
02 ..., WCHAR *pwszObjectName, ... ) {
03 *phr = GetServerPath(pwszObjectName, &pwszObjectName);
04 ...
05 }
06
07 HRESULT GetServerPath(
08 WCHAR *pwszPath, WCHAR **pwszServerPath ) {
09 WCHAR *pwszFinalPath = pwszPath;
10 WCHAR wszMachineName[MAX_COMPUTERNAME_LENGTH_FQDN+1];
11 hr = GetMachineName(pwszPath, wszMachineName);
12 *pwszServerPath = pwszFinalPath;
13 }
14
15 HRESULT GetMachineName(
16 WCHAR *pwszPath,
17 WCHAR wszMachineName[MAX_COMPUTERNAME_LENGTH_FQDN+1])
18 {
19 pwszServerName = wszMachineName;
20 LPWSTR pwszTemp = pwszPath + 2;
21 while ( *pwszTemp != L'\\' )
22 *pwszServerName++ = *pwszTemp++;
23 ...
24 }
```

# Figure 1.2. Flawed logic exploited by the W32.Blaster.Worm

# 1.1. Gauging the Threat

The risk of producing insecure software systems can be evaluated by looking at historic risk and the potential for future attacks. Historic risk can be measured by looking at the type and cost of perpetrated crimes, although it is generally believed that these crimes are underreported. The potential for future attacks can be at least partially gauged by evaluating emerging threats and the security of existing software systems.

# What Is the Cost?

The 2010 CyberSecurity Watch Survey, conducted by CSO magazine in cooperation with the U.S. Secret Service, the Software Engineering Institute CERT Program at Carnegie Mellon University, and Deloitte’s Center for Security and Privacy Services [CSO 2010], revealed a decrease in the number of cybercrime victims between 2007 and 2009 (60 percent versus 66 percent) but a significant increase in the number of cybercrime incidents among the affected organizations. Between August 2008 and July 2009, more than one-third (37 percent) of the survey’s 523 respondents experienced an increase in cybercrimes compared to the previous year, and 16 percent reported an increase in monetary losses. Of those who experienced e-crimes, 25 percent reported operational losses, 13 percent stated financial losses, and 15 percent declared harm to reputation as a result. Respondents reported an average loss of $394,700 per organization because of e-crimes.

Estimates of the costs of cybercrime in the United States alone range from millions to as high as a trillion dollars a year. The true costs, however, are hard to quantify for a number of reasons, including the following:

+   * A high number of cybercrimes (72 percent, according to the 2010 CyberSecurity Watch Survey [CSO 2010]) go unreported or even unnoticed.
+   * Statistics are sometimes unreliable—either over- or underreported, depending on the source (a bank, for example, may be motivated to underreport costs to avoid loss of consumer trust in online banking). According to the 2010/2011 Computer Crime and Security Survey conducted by the Computer Security Institute (CSI), “Fewer respondents than ever are willing to share specific information about dollar losses they incurred” [CSI 2011].
+   * Indirect costs, such as loss of consumer trust in online services (which for a bank, for example, leads to reduced revenues from electronic transaction fees and higher costs for maintaining staff [Anderson 2012]), are also over- or underreported or not factored in by all reporting agencies.
+   * The lines are often blurred between traditional crimes (such as tax and welfare fraud that today are considered