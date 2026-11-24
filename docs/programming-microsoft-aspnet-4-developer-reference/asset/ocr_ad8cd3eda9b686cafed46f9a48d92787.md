```
<location path="Default Web Site/YourApp" allowOverride="false">
<system.web>
<!-- These settings cannot be overridden -->
</system.web>
</location>
```

The ultimate goal of this feature is to enable administrators to control the settings of a server that provides ASP.NET hosting. When a new application is installed in production, changes might be required on the target machine to reflect the native environment of the application. Updating the *machine.config* file on the production machine is not an issue as long as yours is the only application running or if you can directly control and configure all the applications hosted on that machine. However, in an application-hosting scenario, the administrator might decide to lock some machine settings to prevent installed applications from modifying them. In this way, the administrator can preserve, to the extent possible, the integrity of the hosting environment and guarantee that all applications run under the same conditions.

> **Note** By default, nearly all predefined sections can appear within a `<location>` section. In general, sections can be disallowed from appearing in `<location>` by using the `allowLocation` attribute. The `allowLocation` attribute of the `<section>` element determines the section's capability of being customized for a particular path. Set it to `false`, and the section is not allowed to be used within a `<location>` section.

# The `<system.web>` Section

The `<system.web>` section contains all the configuration elements that set up the ASP.NET runtime environment and controls how ASP.NET applications behave. Table 3-3 lists the entire sequence of first-level elements and their override level.

| Section | Overridable | Description |
| :--- | :--- | :--- |
| `<anonymousIdentification>` | Machine, application | Configures identification for users that are not authenticated. |
| `<authentication>` | Machine, application | Sets the authentication mechanism. |
| `<authorization>` | Everywhere | Indicates authorized users. |
| `<browserCaps>` | Everywhere | Lists known browser capabilities. |
| `<clientTarget>` | Everywhere | Lists predefined client targets. |
| `<compilation>` | Everywhere | Settings for batch compilation. |
| `<customErrors>` | Machine, application | Settings for custom error pages. |
| `<deployment>` | Machine only | Indicates how the application is deployed. |