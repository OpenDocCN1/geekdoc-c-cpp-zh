

dependent，我建议为每个项目创建一个单独的属性文件，并将该文件放在 Content 目录中。这将简化维护。

Ant 构建文件和属性文件是链接项目模板中包含的候选文件。构建文件将是一个链接文件，因为其内容可以在不同项目中保持一致，而属性文件将是一个存根文件，因为属性因项目而异。如果您在链接项目中使用这些文件，可能希望为它们分配条件。[18]

为确保 Ant 构建文件和属性文件不会被复制到输出构建中，请为 HTML 目标在高级选项卡上选择“从目标中排除未直接或间接链接的内容”选项。这样可确保在发布文档时，构建文件不会被复制到 Web 服务器。

## A.4. Ant 属性文件 (build.properties)

为属性使用单独的文件，可以更轻松地在不同项目中使用相同的构建文件和属性文件。您可以在一个位置进行所有特定于项目的更改。示例 A.1 显示了一个属性文件，您可以对其进行修改以适应您的项目。

要使用示例 A.1，请将斜体文本替换为项目的正确值，并将文件以 build.properties 为名保存在 Content 目录中。示例 A.2 中的 build.xml 文件期望属性文件使用此名称。

### 示例 A.1 – Ant 属性文件

```
############################################################
# Properties file associated with the build.xml #
# file. Change these values to suit how you #
# have configured Flare and to suit the #
# specific project. #
############################################################
# Change the following properties

project=project_name
pdf_output_file_name=file_name.pdf
username=my_name
targetname=PDF.fltar
script_dir=C:/path/to/scripts
base=C:/path/to/flare/projects
desktop=C:/Users/name/Desktop

############################################################
# You should not need to change the following

prj_path=${base}/${project}
content=${prj_path}/Content
prjname=${prj_path}/${project}.flprj
output=${prj_path}/Output/${username}/PDF
```

## 警告

删除属性定义中的任何尾随空格；Ant 在读取构建属性文件时不会修剪尾随空格。

## A.5. Ant 构建文件 (build.xml)

示例 A.2 中显示的示例构建文件引用了第 11 章中开发的一些脚本。一旦您在属性文件中初始化了属性，即可立即使用此文件。构建文件中可以包含任意数量的目标。您可以调用可执行命令、批处理文件或使用操作系统支持的任何脚本语言编写的脚本。请将示例 A.2 作为自定义构建文件的起点。

### 示例 A.2 – Ant build.xml 文件

```
<?xml version="1.0"?>
<project name="My Project" default="help"> ①
<property file="build.properties"/> ②
<target name="clean" description="Remove temporary files"> ③
<delete>
<fileset dir="./">
<include name="tmp.*"/>
<!-- Include other files here -->
</fileset>
</delete>
</target>
<!-- Use the PHP script to convert comments to annotations -->
<target name="annotations" ④
description="Convert comments to annotations">
<exec executable="php" dir="./">
<arg value="${script_dir}/comment2annotation.php"/>
</exec>
</target>
<!-- Use the PHP script to format pre tags with the class="json"-->
<target name="json" description="Format JSON in file"> ⑤
<property name="file" value=""/>
<exec executable="php" dir="./">
<arg value="${script_dir}/format_json.php"/>
<arg value="${file}"/>
</exec>
</target>
<!-- Build the PDF version -->
<target name="build_pdf" depends="annotations" ⑥
description="Build the PDF target, copy to Desktop">
<exec executable="madbuild.exe" dir="./">
<arg line="--project ${prjname}"/>
<arg line="-target ${targetname}"/>
</exec>
<copy todir="${desktop}" ⑦
file="${output}/${pdf_output_file_name}"
/>
</target>
<!-- Convert docx to HTML -->
<target name="docx2html" ⑧
    description="Convert -Dfile=file.docx to HTML (tmp.html)">
    <property name="file" value=""/>
    <property name="conversion" value="tmp.html"/>
    <exec executable="pandoc" dir=".">
        <arg value="-s"/>
        <arg line="-f docx"/>
        <arg line="-t html"/>
        <arg line="--extract-media=${content}/Resources/Images"/>
        <arg line="${file}"/>
        <arg line="-o ${conversion}"/>
    </exec>
</target>
<target name="help" ⑨
    <echo/>
    <echo message=" Targets:"/>
    <echo message=" --------"/>
    <echo message="clean"/> <!-- Remove temporary files -->
    <echo message="annotations"/> <!-- Create MadCap annotations -->
    <echo message="json -Dfile=value"/> <!-- Format JSON in file -->
    <echo message="docx2html -Dfile=value"/> <!-- Convert .docx to HTML -->
    <echo message="build_pdf"/> <!-- Build PDF and copy to Desktop -->
    <echo message="help"/> <!-- View this help file -->
    <echo/>
</target>
</project>
```

Ant 构建文件的根节点是 `<project>` 标签。`default` 属性设置在运行 `ant` 命令且未指定目标时将执行的目标。将默认目标设置为 `help` 可轻松查看可用目标。

`<property>` 标签上的 `file` 属性引用属性文件。此构建文件期望一个属性文件，该文件定义示例 A.1 中显示的属性。

`<target>` 标签定义 Ant 目标。您使用 `name` 属性的值来调用目标。从本行开始定义的 `clean` 目标会删除临时文件。Ant `delete` 任务会删除与模式 `tmp.*` 匹配的任何文件。您可以通过创建其他 `<include>` 标签来添加其他模式或单个文件。`<fileset>` 标签上的 `dir` 属性指示目标应执行的目录。值 `./` 告诉 Ant 在与构建文件相同的目录中运行此目标。

此目标运行示例 11.5 中显示的 PHP 脚本，该脚本将格式正确的 HTML 注释转换为 MadCap 注释。此目标在当前目录中执行 `php` 命令，并将其传递给由 `<arg>` 标签定义的脚本位置。${script_dir} 的值来自 build.properties 文件。

- 5 此目标运行示例 11.6 中显示的脚本，该脚本用于格式化 JSON 代码块。此目标接受一个由 `file` 属性定义的额外参数，用于 JSON 文件的名称。此属性的值未在构建文件中设置。相反，您使用 `-D` 命令行参数分配一个值，如下所示：

  `ant json -Dfile=myfile.htm`

  将适当的文件名替换为 `myfile.htm`。`file` 属性是目标级属性，这意味着它只能在此目标内使用。此构建文件中使用的所有其他属性都具有文件级作用域，这意味着它们可以被任何目标使用。

- 6 此目标使用 `madbuild.exe` 命令构建项目的 PDF 版本。如果在路径中找不到 `madbuild.exe`，则必须指定完整路径。项目名称和目标在属性文件中设置。`depends` 属性列出 Ant 在运行此目标前必须执行的目标。在此示例中，`annotations` 目标确保在构建 PDF 文件之前将注释转换为 MadCap 注释。您可以使用逗号分隔的列表包含其他依赖项。此目标在 `<arg>` 标签上使用 `line` 属性，该属性允许嵌入空格；`value` 属性不允许。

### 注释

如果您使用的是 Flare 2016 r2 版本，则应将脚本作为预生成命令调用，而不是使用 `depends` 属性（第 11.7 节“预/后生成流程（Flare 2016 r2 及更高版本）”介绍了如何设置预生成命令）。使用预生成命令可确保无论您使用 Flare UI、Ant 还是 `madbuild.exe` 运行生成，都会调用同一组命令。

### 警告

如果您的 `build.xml` 文件是链接文件，并且您包含一个调用 `madbuild.exe` 的目标，请小心；您已创建一个可以自行修改的程序。如果启用了自动同步，生成将使用源构建文件覆盖您的派生构建文件。

- 7 `copy` 任务是 `build_pdf` 目标的一部分；它将 PDF 文件复制到桌面。您可以在目标内执行任意数量的任务。

