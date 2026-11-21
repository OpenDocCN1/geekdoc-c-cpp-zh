

> **注意**
> 
> 项目类型依赖于特定版本的 .NET Framework。更改图 4.11 顶部框架版本下拉列表中选定的条目将相应地筛选项目类型列表。

如前所述，创建新项目也会创建新的包含解决方案。但是，如果您正在创建项目并且 IDE 中已加载解决方案，则“新建项目”对话框会为您提供将新项目添加到现有解决方案的机会。将图 4.11 与图 4.2 进行比较；请注意，有一个以下拉框形式出现的新选项，允许您指示 Visual Studio 是应创建新解决方案还是将项目添加到当前解决方案。

## 网站项目

开发人员在 Visual Studio 2015 中创建 Web 项目有两种不同的方式。Web 应用程序项目是使用我们刚刚讨论的“新建项目”对话框创建的。网站项目的创建方式略有不同。您不是选择“文件”、“新建”、“项目”，而是选择“文件”、“新建”、“网站”。这将启动“新建网站”对话框（请参见图 4.12）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_207_0.png)

与其他项目类型一样，您通过选择预定义模板之一来启动网站项目。除了模板之外，您还需选择目标源语言和网站的位置。位置可以是文件系统、HTTP 站点或 FTP 站点。与其他项目类型不同，网站通常不会在包含解决方案的物理文件夹树中创建。默认情况下，即使选择文件系统对象，生成的源文件也会放在 Visual Studio 2015 项目文件夹下的“Web 站点”文件夹中。

## 注意

网站项目的目标源语言仅表示用于任何代码文件的默认语言。它不会限制您在项目中可以使用的语言。例如，使用 C# 作为目标语言创建的网站项目仍然可以包含 Visual Basic 代码文件。

创建网站后，您可以像在 IDE 中管理其他项目类型一样来管理和维护它。

您可能想知道 Web 应用程序项目和网站项目之间的区别。一个关键区别是这两种不同项目类型的生成方式。Web 应用程序项目使用与其他 .NET 项目类型相同的生成模型；也就是说，项目中的所有代码都编译成单个程序集。然而，网站项目支持动态生成模型，即特定页面的代码在用户首次访问该页面时在运行时生成。在此模型中，每个页面都有自己的程序集。这两种项目类型之间还有许多其他区别，如第 V 部分“构建 Web 应用程序”中所述。

## 使用项目定义文件

与解决方案一样，项目在文件中维护其结构信息。这些文件根据其底层语言具有不同的扩展名。例如，Visual Basic 项目文件具有 .vbproj 扩展名，而 Visual C# 项目文件具有 .csproj 扩展名。

每个项目定义文件都包含描述源文件和各种项目属性及选项所需的所有信息。这包括以下内容：

- 生成配置
- 项目引用和依赖项
- 源代码文件位置/类型

Visual Basic 和 Visual C# 项目定义文件基于相同的架构。清单 4.2 包含 Visual C# 项目定义文件的片段。

## 清单 4.2 Visual C# 项目定义文件的内容

单击此处查看代码图像

```
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" DefaultTargets="Build"
xmlns="http://schemas.microsoft.com/developer/msbuild/:
<Import
Project="$(MSBuildExtensionsPath)\$(MSBuildToolsVersion"
Condition="Exists('$(MSBuildExtensionsPath)\$(MSBuildT"
/>
<PropertyGroup>
<Configuration Condition=" '$(Configuration) =="
''">Debug</Configuration>
<Platform Condition=" '$(Platform) == ''"
">AnyCPU</Platform>
<ProjectGuid>{65C9998A-C3F7-4299-B91E-030499362F80}</ProjectGuid>
<OutputType>WinExe</OutputType>
<AppDesignerFolder>Properties</AppDesignerFolder>
<RootNamespace>WindowsFormsApplication1</RootNamespace>
<AssemblyName>WindowsFormsApplication1</AssemblyName>
<TargetFrameworkVersion>v4.5</TargetFrameworkVersion>
<FileAlignment>512</FileAlignment>
</PropertyGroup>
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Debug|AnyCPU' ">
<PlatformTarget>AnyCPU</PlatformTarget>
<DebugSymbols>true</DebugSymbols>
<DebugType>full</DebugType>
<Optimize>false</Optimize>
<OutputPath>bin\Debug\</OutputPath>
<DefineConstants>DEBUG;TRACE</DefineConstants>
<ErrorReport>prompt</ErrorReport>
<WarningLevel>4</WarningLevel>
</PropertyGroup>
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
<PlatformTarget>AnyCPU</PlatformTarget>
<DebugType>pdbonly</DebugType>
<Optimize>true</Optimize>
<OutputPath>bin\Release\</OutputPath>
<DefineConstants>TRACE</DefineConstants>
<ErrorReport>prompt</ErrorReport>
<WarningLevel>4</WarningLevel>
</PropertyGroup>
<ItemGroup>
<Reference Include="System" />
<Reference Include="System.Core" />
<Reference Include="System.Xml.Linq" />
<Reference Include="System.Data.DataSetExtensions" />
<Reference Include="Microsoft.CSharp" />
<Reference Include="System.Data" />
<Reference Include="System.Deployment" />
<Reference Include="System.Drawing" />
<Reference Include="System.Windows.Forms" />
<Reference Include="System.Xml" />
</ItemGroup>
<ItemGroup>
<Compile Include="Form1.cs">
<SubType>Form</SubType>
</Compile>
<Compile Include="Form1.Designer.cs">
<DependentUpon>Form1.cs</DependentUpon>
</Compile>
<Compile Include="Program.cs" />
<Compile Include="Properties\AssemblyInfo.cs" />
<EmbeddedResource Include="Properties\Resources.resx">
<Generator>ResXFileCodeGenerator</Generator>
<LastGenOutput>Resources.Designer.cs</LastGenOutput>
<SubType>Designer</SubType>
</EmbeddedResource>
<Compile
Include="Properties\Resources.Designer.cs">
<AutoGen>True</AutoGen>
<DependentUpon>Resources.resx</DependentUpon>
</Compile>
<None Include="Properties\Settings.settings">
<Generator>SettingsSingleFileGenerator</Generator>
<LastGenOutput>Settings.Designer.cs</LastGenOutput>
</None>
<Compile
Include="Properties\Settings.Designer.cs">
<AutoGen>True</AutoGen>
<DependentUpon>Settings.settings</DependentUpon>
<DesignTimeSharedInput>True</DesignTimeSharedInput>
</Compile>
<ItemGroup>
<None Include="App.config" />
</ItemGroup>
<Import
Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets"
/>
<!-- To modify your build process, add your task
inside one of the targets below and uncomment it.
Other similar extension points exist, see
Microsoft.Common.targets.
<Target Name="BeforeBuild">
</Target>
<Target Name="AfterBuild">
</Target>
-->
</Project>
```

此项目定义文件与 Visual Basic 项目的文件看起来基本相同。

## 使用项目

作为源代码容器，项目主要充当设置应用程序。它们用于控制和组织源代码文件以及与整个生成和编译过程相关的各种属性。（您将在第 11 章“部署代码”中深入了解生成过程。）与解决方案一样，项目可以包含与其开发相关的各种项。项目是语言特定的。您不能在特定项目中混合使用不同的语言。解决方案没有类似的限制：一个解决方案可以包含多个项目，每个项目使用不同的语言。

## 项目项

创建项目后，默认情况下它包含一个或多个项目项。这些默认项因您选择的项目模板和项目的语言而异。例如，使用 C# Windows 窗体应用程序模板创建项目会生成 `Form1.cs` 文件、`Form1.Designer.cs` 文件和 `Program.cs` 文件。项目还预配置了针对给定项目类型合理的引用和属性：Windows 窗体应用程序模板包含对 `System.Windows.Forms` 程序集的引用，而类库模板则不包含。

项目（如同解决方案）可以在其中包含子文件夹，您可以使用这些子文件夹更好地管理和分组项目项。与解决方案不同，您在项目中创建的文件夹是物理文件夹；它们在项目目录结构的磁盘上创建。这些是物理项目项的示例。源代码文件在本质上也是物理文件。

项目可以包含虚拟项（仅指向项目结构中不实际以物理形式存在的项的指针或链接的项）。例如，对其他程序集、数据库连接和虚拟文件夹的引用。（虚拟文件夹在第 5 章中描述。）图 4.13 说明了完整描述的解决方案和项目。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_211_0.png)

图 4.13 项目结构。

## 项目属性

与解决方案属性一样，项目属性是通过“项目”、“属性”菜单访问的一系列属性页来查看和设置的。这些属性页托管在称为项目设计器的对话框中。图 4.14 显示了为示例 Visual Basic 类库项目显示的项目设计器。不同语言和不同项目类型实际上会在项目设计器中显示不同的属性页。例如，Visual Basic 项目的“应用程序”属性页与相同的 Visual C# 项目的属性页外观不同，包含的信息也略有不同（尽管页面的基本意图保持不变）。

