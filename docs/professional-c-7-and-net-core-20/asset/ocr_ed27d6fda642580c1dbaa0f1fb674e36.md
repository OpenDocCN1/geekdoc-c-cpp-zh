```
# Xml project files
*.{csproj,vbproj,vcxproj,vcxproj.filters,proj,projitems,shproj}]
indent_size = 2

# Xml config files
*.{props,targets,ruleset,config,resx,resx,vsixmanifest,vact}]
indent_size = 2

# JSON files
{*.json}
indent_size = 2

# Dotnet code style settings:
[*.cs]
# Sort using and Import directives with System.* appearing first
dotnet_sort_system_directives_first = true

# Don't use this. qualifier
dotnet_style_qualification_for_field = false:suggestion
dotnet_style_qualification_for_property = false:suggestion
dotnet_style_qualification_for_method = false:suggestion

# use int x = ... over Int32
dotnet_style_predefined_type_for_locals_parameters_members = true:suggestion

# use Int.MaxValue over Int32.MaxValue
dotnet_style_predefined_type_for_member_access = true:suggestion

# Require var all the time.
csharp_style_var_for_built_in_types = true:suggestion
csharp_style_var_when_type_is_apparent = true:suggestion
csharp_style_var_elsewhere = true:suggestion

# Dealflow throw expressions.
csharp_style_throw_expression = false:suggestion

# Newline settings
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true
csharp_new_line_before_members_in_object_initializers = true
csharp_new_line_before_members_in_anonymous_types = true
```

Using this .editorconfig file, you can see a suggestion by typing int x = 42 as shown in Figure 18-29. Pay attention because you might need to re-open your source code after changing .editorconfig to have the new configuration activated.

> NOTE You can get details about the file format, plugins for various editors, the editorconfig project page, and more on http://editorconfig.org.

# Learning and Understanding Other Windows

In addition to the code editor and Solution Explorer, Visual Studio provides other windows that enable you to view and/or manage your projects from different points of view.