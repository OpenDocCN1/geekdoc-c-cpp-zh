![](bbox=[0.185, 0.065, 0.835, 0.415])

Figure 10.2: WCF Service Configuration Editor

There are at least two ways to modify the App.config file. Since the file contains XML, it can be edited with any text editor. In addition, Visual Studio provides a special editor: the WCF Service Configuration Editor, which you can run from the Visual Studio Tools menu. Figure 10.2 shows the WCF Service Configuration Editor changing the service binding.

The App.config file is optional because WCF services are entirely configurable in code. If you choose to take this route, you create a problem for yourself because even the smallest change requires source code changes and the resulting need to rebuild and redeploy your binaries. The architects of WCF designed the system to support both code configurations and config file configurations. Config files allow WCF services to be field-tweaked to meet site-specific requirements. In most cases, config file changes take precedence over code configuration changes; the one exception, for security settings, allows developers to hard-code the minimum security settings for a WCF service.

# 10.2.3 Setting the Host Address

Another change is needed to the auto-generated WCF service. This time, network addressability is the issue and not fixing an incompatibility. The auto-generated App.config file has a host address with http://localhost.