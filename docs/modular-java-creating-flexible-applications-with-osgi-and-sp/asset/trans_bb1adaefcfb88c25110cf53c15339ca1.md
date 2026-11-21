
## 发布一个版本

到目前为止，我们一直处于开发模式，并将项目版本保持在 1.0.0-SNAPSHOT。但现在，当我们创建一个分发版以将项目投入生产时，最好将版本号提升到最终的 1.0.0，然后从 1.0.0 项目构建我们的分发 zip 文件。

由于我们的项目基于 Pax Construct（而 Pax Construct 本身基于 Maven），我建议使用 Maven 发布插件。该插件负责提升版本号的工作，甚至在执行发布之前确保项目处于可发布状态。发布插件的详细信息超出了本书的范围，但如果您想了解更多，请访问发布插件主页。

- http://maven.apache.org/plugins/maven-release-plugin

## 创建分发项目

由于我们的项目基于 Maven（多亏了 Pax Construct），我们有机会使用 Maven 的 assembly 插件。assembly 插件是将项目构件和依赖收集到 zip 文件中以进行分发的完美方式。我们只需要一个项目，其中包含 assembly 插件要收集的所有 bundle 作为依赖。

幸运的是，我们的应用程序需要的绝大多数 bundle 已经在一个 Maven POM 文件中列出。每次我们使用 pax-import-bundle 将依赖 bundle 添加到项目时，它都会在 provision 目录的 pom.xml 文件中添加一个 dependency 元素。因此，我们将以 provisioning pom.xml 为基础创建分发项目的 pom.xml 文件，以便它继承其依赖。

首先，创建分发项目。Pax Construct 在这里帮不了我们太多，因此我们将求助于标准 DOS/shell 命令：

```
dwm$% mkdir dist
dwm$% cd dist
dist%
```

然后，我们将在 dist 目录中开始创建 Maven pom.xml 文件。

下载 wmps-dst/pom.xml

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
    http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <relativePath>../provision/</relativePath>
    <groupId>com.dudewheresmyjar.dude.build</groupId>
    <artifactId>provision</artifactId>
    <version>1.0.0</version>
  </parent>

  <groupId>com.dudewheresmyjar</groupId>
  <artifactId>distribution</artifactId>
  <packaging>pom</packaging>
  <name>Dude, Where's My JAR? Application Packager</name>

  <version>1.0.0</version>

  <repositories>
    <repository>
      <id>OPS4J</id>
      <url>http://repository.ops4j.org/maven2/</url>
    </repository>
    <repository>
      <id>com.springsource.repository.bundles.external</id>
      <name>SpringSource Enterprise Bundle Repository (External Bundles)</name>
      <url>http://repository.springsource.com/maven/bundles/external/</url>
    </repository>
  </repositories>

  <build>
    <plugins>
      <plugin>
        <artifactId>maven-assembly-plugin</artifactId>
        <configuration>
          <finalName>dude-${project.version}</finalName>
          <descriptors>
            <descriptor>src/main/assembly/assembly.xml</descriptor>
          </descriptors>
        </configuration>
      </plugin>
    </plugins>
  </build>

  <dependencies>
  </dependencies>
</project>
```

通过将分发 pom.xml 基于 provisioning pom.xml，分发项目将继承 provisioning pom.xml 中的所有依赖。这将使这些依赖可供 assembly 插件用于放置在分发 zip 文件中。

但这还不够。虽然项目的许多依赖都在 provisioning pom.xml 文件中列出，但也有一些没有。首先，我们自己的项目 bundle（domain、spider、index、web 和 ui）不在 provisioning pom.xml 文件中。因此，我们需要自己将这些依赖添加到分发 pom.xml 中：

下载 dwms/pom/dist/pom.xml

```
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>domain</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>spider</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>index</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar</groupId>
<artifactId>web</artifactId>
<version>${project.version}</version>
<type>war</type>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar.duke</groupId>
<artifactId>ui</artifactId>
<version>${project.version}</version>
</dependency>
<dependency>
<groupId>com.dudewheresmyjar.duke</groupId>
<artifactId>org.compass-project.compass</artifactId>
<version>2.1.1-SNAPSHOT</version>
</dependency>
```

由于我们将使用 Pax Runner，需要确保它可用。

下载 dwmp/dist/pom.xml

```
<dependency>
<groupId>org.ops4j.pax.runner</groupId>
<artifactId>pax-runner</artifactId>
<version>0.17.0</version>
</dependency>
```

最后，我们需要确保包含 OSGi 框架本身。如果不包含 Equinox bundle，Pax Runner 在启动应用程序时会尝试自行获取它们。但如果我们将这些 bundle 包含在分发中，就可以省去它的麻烦：

下载 dwmp/dist/pom.xml

```
<dependency>
<groupId>org.eclipse</groupId>
<artifactId>osgi</artifactId>
<version>3.4.2.v20080826-1230</version>
</dependency>
<dependency>
<groupId>org.eclipse.osgi</groupId>
<artifactId>equinox.util</artifactId>
<version>3.1.300.v20080303</version>
</dependency>
<dependency>
<groupId>org.eclipse.osgi</groupId>
<artifactId>services</artifactId>
<version>3.1.200.v20070605</version>
</dependency>
```

现在让我们将注意力转向 assembly 插件。请注意，它被配置为创建一个基名称包含 "dude-" 和项目版本的 assembly。至于 assembly 中包含的内容，插件会参考 src/main/assembly/assembly.xml 中的描述符文件。接下来，让我们创建该描述符文件。

## 定义分发

同样，我们需要手动创建存放 assembly 描述符的目录。使用 Unix mkdir 命令：

```
dist% mkdir -p src/main/assembly
dist%
```

现在，在 src/main/assembly 目录中，我们将创建以下 assembly.xml 文件：

```
<assembly>
  <formats>
    <format>zip</format>
  </formats>
  <dependencySets>
    <dependencySet>
      <useTransitiveDependencies>false</useTransitiveDependencies>
      <outputDirectory>/lib</outputDirectory>
      <includes>
        <include>*:*:*</include>
        <include>org.eclipse.osgi:org.eclipse.equinox.cm:*</include>
      </includes>
      <excludes>
        <exclude>org.eclipse.*</exclude>
        <exclude>org.eclipse.osgi:org.eclipse.osgi</exclude>
        <exclude>org.eclipse.osgi:org.eclipse.osgi.services</exclude>
        <exclude>org.eclipse.osgi:services</exclude>
        <exclude>org.eclipse.osgi:util:*</exclude>
        <exclude>org.ops4j.pax.runner:*</exclude>
      </excludes>
    </dependencySet>
    <dependencySet>
      <outputDirectory>/bin</outputDirectory>
      <includes>
        <include>org.ops4j.pax.runner:*</include>
      </includes>
    </dependencySet>
  </dependencySets>
  <repositories>
    <repository>
      <outputDirectory>/equinox</outputDirectory>
      <includes>
        <include>org.eclipse:*</include>
        <include>org.eclipse.osgi:*</include>
      </includes>
    </repository>
  </repositories>
  <fileSets>
    <fileSet>
      <directory>src/main/etc</directory>
      <fileMode>0755</fileMode>
      <outputDirectory></outputDirectory>
    </fileSet>
  </fileSets>
</assembly>
```

这个 assembly 描述符有点复杂，所以让我们逐行分析它。

首先，第 2 到 4 行告诉 assembly 插件我们想要创建一个 zip 文件。由于我们将 assembly 插件配置为最终名称为 dude-${project.version}，这意味着 assembly 插件将生成一个名为 dude-1.0.0.zip 的文件。

接下来是两个依赖集（第 6 到 29 行），用于将项目依赖拉入 assembly。第一个依赖集（第 7 到 22 行）将把项目的所有依赖放在 assembly 的 lib 目录中。也就是说，它会放置所有依赖，除了 group ID 为 org.eclipse、org.eclipse.osgi 或 org.ops4j.pax.runner 的依赖。我们需要将这些依赖放在 assembly 的其他位置。

第二个依赖集（第 23 到 28 行）将 Pax Runner JAR 文件放在 assembly 的 bin 目录中。稍后，我们将创建一个执行此 JAR 以启动应用程序的脚本。

但首先，我们继续使用 <repositories> 元素（第 31 到 39 行）探索 assembly 描述符。当 Pax Runner 启动时，它会尝试从 Maven 仓库安装 Equinox bundle。通常，该仓库会位于互联网上的某个位置。但为了避免启动期间不必要的网络通信，我正在使用 <repositories> 在 assembly 内部创建一个微型 Maven 仓库。这样，Pax Runner 就能从 equinox 目录中找到 Equinox bundle，而无需访问互联网。

最后，<fileSets> 元素（第 41 到 47 行）会收集 src/main/etc 目录中的所有构件，并使其在 assembly 的根目录中可用。具体来说，这将收集启动脚本。并且它会将其模式设置为 0755，使其在 Unix 文件系统中可执行。

说到启动脚本，那是我们要添加到分发项目的最后一件事了。

## 启动脚本

请回顾，assembly 描述符中的一个依赖集将 Pax Runner JAR 文件放在 assembly 的 bin 目录中。Pax Runner 作为可执行 JAR 文件提供，但它无法自行启动。因此，我们需要创建一个运行该 JAR 文件的脚本：

下载 wdmj/start/etc/main/etc/bin/start.sh

```
exec java -jar pax-runner-0.17.0.jar
```
