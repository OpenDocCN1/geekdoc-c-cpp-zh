

要在命令行上运行 Closure Compiler，请键入以下内容：

```
java -jar compiler.jar [options] --js [file] --js_output_file [outputfile]
```

例如：

```
java -jar compiler.jar --compilation_level SIMPLE_OPTIMIZATIONS --js core/core.js --js_output_file core/core-min.js
```

此命令在 `core/core.js` 上运行 Closure Compiler，并将结果输出到 `core/core-min.js`。Ant 目标基本上与 YUI Compressor 使用的目标相同：

```
<target name="minify">
  <apply executable="java" failonerror="true">
    <fileset dir="${build.dir}" includes="**/*.js"/>
    <mapper type="glob" from="*.js" to="${build.dir}/*-min.js"/>
    <arg line="-jar"/>
    <arg path="${closure}"/>
    <arg line="${closure.options}"/>
    <arg line="-js"/>
    <srcfile/>
    <arg line="-js_output_file"/>
    <targetfile/>
  </apply>
</target>
```

除了更改 JAR 文件路径和命令行选项外，此目标与 minify 目标几乎完全相同。最终结果相同：构建目录中的每个 JavaScript 文件都会被缩小，并输出到带有 `-min` 后缀的第二个文件中。

Build 具有一个 `<closure>` 任务，它封装了所有这些功能。你可以使用 `compilation-level` 属性设置编译级别。与 `yuicompressor` 任务一样，`outputdir` 属性是必需的，并指示缩小后的文件应放置的位置。示例如下：

```
<target name="minify">
  <closure outputdir="${build.dir}" compilation-level="SIMPLE_OPTIMIZATIONS">
    <fileset dir="${build.dir}" includes="**/*.js" />
  </closure>
</target>
```

`<closure>` 任务会自动将 `-min` 后缀添加到它创建的所有文件中。你可以包含一个或多个元素以一次性缩小所有内容。

## 使用 UglifyJS 进行缩小

UglifyJS 最常通过 npm（Node.js 包管理器）在命令行上使用。在安装 UglifyJS 之前，你必须先安装 Node.js 和 npm，安装命令如下：

```
sudo npm install -g uglify-js
```

UglifyJS 命令行界面也有大量选项。但是，最常用的是：

- `--beautify`: 对代码进行美化而非缩小它
- `--no-mangle`: 关闭函数和变量名替换
- `--no-mangle-functions`: 仅关闭函数名替换
- `--no-dead-code`: 启用删除不可达代码

UglifyJS 在命令行上的基本格式是：

```
uglifyjs [options] -o [outputfile] [file]
```

例如：

```
uglifyjs --no-mangle-functions -o core/core-min.js core/core.js
```

此命令在 core/core.js 上运行 UglifyJS，并将结果输出到 core/core-min.js。重要的是，原始文件必须放在所有其他选项之后。

与其他缩小工具一样，最好将首选选项放入属性文件中，如下所示：

```
src.dir = ./src
lib.dir = ./lib
uglifyjs = uglifyjs
uglifyjs.options = --no-mangle-functions
```

UglifyJS 的 Ant 目标比其他目标稍微简单一些，因为它是一个独立的可执行文件。不要将 <apply> 的 executable 属性设置为 Java，而应将其设置为 uglifyjs。然后像往常一样传递其他信息：

```
<target name="minify">
<apply executable="uglifyjs" failonerror="true">
<fileset dir="${build.dir}" includes="**/*.js"/>
<mapper type="glob" from="*.js" to="${build.dir}/*.min.js"/>
<arg line="${uglifyjs.options}"/>
<arg line="-o"/>
<targetfile>
<srcfile/>
</apply>
</target>
```

`minify` 目标与本章中其他目标具有相同的基本格式，并产生类似的结果。构建目录中的所有文件都会被缩小，并放置到带有 `-min` 后缀的文件中。

Builder 具有一个 `uglifyjs` 任务，可简化 UglifyJS 的使用。每个命令行选项都可作为属性可用（不带前导 --），与其他缩小任务一样，`outputdir` 属性是必需的。示例如下：

```
<target name="minify">
    <uglifyjs outputdir="${build.dir}" no-mangle-functions="true">
        <fileset dir="${build.dir}" includes="*.js" />
    </uglifyjs>
</target>
```

`uglifyjs` 任务的工作方式与其他任务相同：`-min` 会自动添加到缩小后的文件名中，并且你可以指定任意数量的 `<fileset>` 元素。

## 压缩

JavaScript 文件的缩小是部署前的第一步。第二步是在传输过程中将文件压缩得尽可能小。本章中提到的缩小工具都不对 JavaScript 执行压缩（即使 YUI Compressor 也只执行缩小）。压缩通常发生在过程的后期，要么在运行时使用 Web 服务器上的 HTTP 压缩，要么在构建时进行。

### 运行时压缩

大多数 Web 服务器都能够对文件执行运行时压缩。在实践中，此类压缩通常仅针对基于文本的文件（如 JavaScript、HTML 和 CSS）进行。现代浏览器都支持 HTTP 压缩，并会在请求中发送一个 HTTP 头，指示支持的压缩类型。例如：

> Accept-Encoding: gzip, deflate

当服务器在请求中看到此 HTTP 头时，它知道浏览器能够解压使用 gzip 或 deflate 压缩的文件。当服务器发送响应时，它会设置一个指示所用压缩类型的头，例如：

> Content-Encoding: gzip

此头告诉浏览器，响应体已被 gzip 压缩，在使用前必须解压。

Apache 2 是最流行的 Web 服务器之一，它将 HTTP 压缩作为 mod_deflate 模块内置。该模块默认启用，并会自动压缩 JavaScript、HTML、CSS 和 XML 文件。如果你使用的是 Apache 2，那么无需进行任何进一步配置即可压缩 JavaScript 文件。

Nginx 是另一个流行的 Web 服务器，它也使用 gzip 内置了 HTTP 压缩。JavaScript、HTML、CSS 和 XML 文件的压缩也默认启用。如果你使用的是 Nginx，则无需进一步配置即可为 JavaScript 启用压缩。

![](img/b5952fb0eafff982c42c2013b569fa4e_175_0.png)

Internet Explorer 6 及更早版本在某些情况下存在 HTTP 压缩问题。如果需要，Apache 2 和 Nginx 允许你为这些浏览器关闭 HTTP 压缩。由于微软从 2012 年开始自动将所有人从 Internet Explorer 6 升级到 Internet Explorer 8，这不再应该是大问题。

### 构建时压缩

如果你希望在没有任何服务器干预的情况下自行分发压缩文件，可以选择在构建时压缩 JavaScript 文件。jQuery 构建了主 JavaScript 文件的 gzip 版本，并从 `http://jquery.com` 提供下载。由于 Ant 的 `<gzip>` 任务，gzip 是在构建时执行压缩的最简单方法。

`<gzip>` 任务仅适用于单个文件。你将 `src` 属性指定为要压缩的文件名，将 `destfile` 属性指定为输出文件。例如：

```xml
<gzip src="${build.dir}/build.js" destfile="${build.dir}/build.js.gz"/>
```

此任务对 build.js 文件进行 gzip 压缩，并将结果输出到 build.js.gz。如果你只需要对单个文件进行 gzip 压缩，当然可以这样使用 gzip。例如：

```xml
<target name="compress">
    <gzip src="${build.dir}/build.js" destfile="${build.dir}/build.js.gz"/>
</target>
```

在这种情况下，文件名应存储在属性中，以便日后轻松更改。

要在不显式设置文件名的情况下对多个文件进行 gzip 压缩，需要一点创造力。Ant 没有原生的遍历文件列表的方法。但是，可以在 Ant 内部使用 JavaScript 来提供此行为。

Ant 的 `<script>` 任务允许你使用多种语言编写脚本，JavaScript 只是其中一种。要指定使用的语言为 JavaScript，请将 `language` 属性设置为 "javascript"。之后，用 CDATA 分隔符括起来 `<script>` 元素的内容，如下所示：

