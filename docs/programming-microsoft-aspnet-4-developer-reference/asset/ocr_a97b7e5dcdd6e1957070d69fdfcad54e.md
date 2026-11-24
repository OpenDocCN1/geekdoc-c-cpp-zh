# The <configProtectedData> Section

ASP.NET lets you encrypt specific sections of configuration files that might contain sensitive data. It does that through industry-standard XML encryption. XML encryption (which you can learn more about at http://www.w3.org/TR/xmlenc-core) is a way to encrypt data and represent the result in XML.

Encryption of configuration sections is optional, and you can enable it for any configuration sections you want by running a command-line tool, as you’ll see later in this chapter in the section “Managing Configuration Data.”

You can specify the type of encryption you want by selecting the appropriate provider from the list of available encryption providers. The .NET Framework 4.0 comes with two predefined providers: DPAPIProtectedConfigurationProvider and RSAProtectedConfigurationProvider: The former uses the Windows Data Protection API (DPAPI) to encrypt and decrypt data; the latter (the default provider) uses the RSA encryption algorithm to encrypt and decrypt data.

Most configuration sections that are processed by the managed configuration system are eligible for protection. The <configProtectedData> section itself, though, can’t be protected. In this case, clear text is necessary to describe the behavior of the system. Similarly, sections consumed by the CLR from Win32 code or from ad hoc managed XML parsers can’t be protected by this system because they don’t employ section handlers to consume their configuration. This includes at least the following sections: <processModel>, <runtime>, <mscorlib>, <startup>, and <system.runtime.remoting>.

# The <system.web.extensions> Section

This section contains elements that configure AJAX-related services and control their behavior. The section is laid out as shown here:

```
<system.web.extensions>
    <scripting>
        <scriptResourceHandler
            enableCompression="true|false"
            enableCaching="true|false" />
    </scripting>
    <webServices>
        <jsonSerialization ... />
        <authenticationService ... />
        <roleService ... />
        <profileService ... />
    </webServices>
</system.web.extensions>
```

The scriptResourceHandler element allows you to specify whether script files embedded as resources in a given application assembly are to be cached or compressed. Both options are false by default.