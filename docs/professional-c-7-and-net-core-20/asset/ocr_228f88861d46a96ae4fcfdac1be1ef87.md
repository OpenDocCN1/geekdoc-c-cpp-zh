In the following code snippet, the first environment tag is used to show the containing content only when running in Development and Staging environments using the include attribute. The second environment tag excludes the Production environment; thus, the containing content is shown in Development, Staging, and other environments that can be configured (code file MVC5SampleApp/Views/TagHelpers/EnvironmentHelper.cshtml):

```
<environment include="Development, Staging*">
    <div>This shows up for the <strong>Development</strong></div>
    and <strong>Staging</strong> environments</div>
</environment>
<environment exclude="Production">
    <div>Not visible in the <strong>Production</strong> environment</div>
</environment>
```

You can configure the active environment by setting the environmental variable ASPNETCORE_ENVIRONMENT, which can be done with the project settings in Visual Studio (see Figure 31-12), or by configuring the launchsettings.json file.

![](bbox=[0.1, 0.34, 0.87, 0.86])

# FIGURE 31-12