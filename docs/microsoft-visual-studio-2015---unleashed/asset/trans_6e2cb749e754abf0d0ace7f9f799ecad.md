
实际站点。

## wwwroot 和其他重要目录

ASP.NET 网站使用约定和“特殊”目录来分组文件（如图 17.3 所示）。Controllers、Models 和 Views 等常规文件夹可让您轻松组织代码。特殊目录代表了 ASP.NET 工作方式的约定，以及它存储项目代码之外所需项目的位置。

其中一个目录是 wwwroot，它是 ASP.NET 5 中的新增内容。它代表您站点的实际根目录，如 http://mydomain/。它用于存储项目中的静态文件，例如图片、样式表、JavaScript 文件等。将静态文件放在此常见位置可使引用它们更加容易；它还允许 ASP.NET 将这些静态文件直接提供给客户端（因为它知道不需要处理或编译它们）。

默认 ASP.NET 5 网站模板的 wwwroot 已经包含您的样式表（css/site.css）以及 lib 文件夹中的关键客户端 JavaScript 框架，如 Bootstrap 和 jQuery（这些文件在编译时由 Gulp 任务放置在那里）。其他项目也会最终位于 wwwroot 文件夹中。这包括处理后的 CSS 文件、压缩的 JavaScript、优化的图片、编译为 JavaScript 的 TypeScript 等。通常，在您创建、编辑和完善这些项目时，其源代码位于 wwwroot 之外。然后您会编写任务（使用 Gulp 等工具，如您不久将看到）来处理或编译这些文件，并将结果放入 wwwroot 以供客户端使用。

例如，您可能有一个为特定网站编写的 JavaScript 库。在您随时间编辑和完善它时，会将该代码保留在 wwwroot 之外。当需要运行（或发布）代码时，您会希望通过称为“压缩”的过程对其进行优化以加快处理速度。这会获取 JavaScript 文件并删除空格（以及其他内容）以使其处理速度大大提高。为此，您会编写一个 Gulp 任务，指示它在编译时压缩代码并将结果推送到 wwwroot。

ASP.NET 包含许多类似 wwwroot 的特殊文件夹。以下是用作定义 ASP.NET 网站约定的众多目录的参考：

- **属性**—用于定义应用程序的设置和属性。此文件夹包含一个名为 AppSettings 的类。在此您可以定义对整个网站有用的属性。

- **引用**—控制应用程序引用的其他 .NET 库。默认情况下，ASP.NET 5 模板同时引用完整的 DNX 和 DNX Core。引用通常通过 NuGet 管理，但也可能是特定于项目的引用或连接服务引用。

- **wwwroot**—您网站的根目录。用于包含和提供静态文件。（参见前面的讨论。）

- **依赖项**—对应用程序依赖的客户端库及其生成任务进行分组。这些依赖项在 bower.json 配置文件中管理；任务在任务运行器资源管理器中管理。参见即将到来的部分，“ASP.NET 5 依赖项和包管理器”。

- **编译器**—存储编译配置代码。在当前版本中，这是一个用于预编译 Razor 视图以减少首次使用编译时间的文件。

- **迁移**—与 Entity Framework 配合使用，包含用于随着代码演进迁移数据库更改和更新的代码。

- **MVC 文件夹（Models、Views 和 Controllers）**—用于对网站中的关键代码项进行分组的文件夹。`Models` 文件夹包含表示数据模型的类文件。`Views` 文件夹是存储用于呈现用户界面的 `.cshtml` 标记页面的位置。`Controllers` 文件夹用于编写代码以拦截 Web 请求并返回响应（通常通过与 Models 和 Views 协作）。参见即将到来的部分，“使用 ASP.NET 5/MVC 6 创建 Web 应用程序”。

## 项目文件

众多文件和文件类型定义了典型的 ASP.NET 网站。您只需查看“添加新项”对话框（在解决方案资源管理器中右键单击网站，选择“添加”，然后选择“新建项”）即可了解可以添加到网站的众多文件类型。有您经常使用的文件，例如 Web 视图/分部视图和类。您可能还会使用配置文件并编写大量 JavaScript。表 17.1 列出了可能存在于任何给定 ASP.NET 5/MVC 6 Web 应用程序中的一些更常见文件。该表包括给定的项模板名称（来自“添加新项”对话框）、文件扩展名和简短描述。

| 项模板 | 扩展名 | 说明 |
| :--- | :--- | :--- |
| HTML 页面 | .html | 标准 HTML 网页。 |
| 样式表 | .css | 用于定义视觉样式和行为的层叠样式表。 |
| MVC 视图页 | .cshtml | 类似于 HTML 页面，包含 HTML 标记，但也包含服务器端处理的代码。 |
| JavaScript 文件<br>AngularJS 控制器<br>AngularJS 指令<br>AngularJS 模块<br>Grunt 配置文件<br>Gulp 配置文件 | .js | 包含客户端 JavaScript 的文件，包括针对 AngularJS、Grunt 和 Gulp 等框架编写的文件。 |
| ASP.NET 配置文件<br>Bower JSON 配置文件<br>NPM 配置文件<br>JSON 文件 | .json | JSON 文件包含使用 JavaScript 对象表示法描述的数据。ASP.NET 还使用此表示法用于各种配置文件。 |
| 类<br>MVC 控制器类<br>Web API 控制器类<br>启动类 | .cs.vb | 包含编译并在服务器上运行的 C#/VB 代码。用于定义 MVC 控制器、类库和其他类型。 |
| CoffeeScript 文件 | .coffee | 包含 CoffeeScript（一种编译为 JavaScript 的语言）的文件。CoffeeScript 使编写 JavaScript 更加容易和简洁。 |
| LESS 样式表 | .less | 用于定义 LESS CSS 的文件。LESS 是 CSS 的扩展，包含变量等功能，并在发送到浏览器时作为 CSS 处理。 |
| SCSS 样式表 (SASS) | .scss | 用于编写 Sass 样式表的文件。Sass 是一种脚本语言，输出为 CSS。 |

## 配置文件

ASP.NET 5 引入了 JSON 配置文件。JSON 代表 JavaScript 简单对象表示法，开发者使用它来交换数据。它取代了大多数 HTTP Web 服务中的 XML，因为 XML 被认为过于庞大和复杂。Microsoft 现在已将基于 XML 的 .config 文件替换为用于配置的新 .json 文件。接下来的部分（“ASP.NET 5 依赖项和包管理器”）说明了如何使用和编辑这些各种配置文件。以下是您在 ASP.NET 5.0 站点中将遇到的许多 .json 配置文件的参考：

- **global.json**—用于在解决方案级别定义设置（文件位于解决方案项文件夹中）；它还允许项目到项目的引用。

- **project.json**—这是项目的主配置文件。在此您定义站点依赖的框架版本、其他依赖包（来自 NuGet）、预期的 Web 主机、Web 根目录、客户端包管理器等。

- **config.json**—一个可用于项目配置项（例如数据库连接字符串）的配置文件。这依赖于 `Microsoft.Framework.ConfigurationModel.Json` 来从配置文件中读取值。

- bower.json—用于管理站点可能依赖的客户端 JavaScript 包，例如 jQuery 和 Bootstrap。

- package.json—配置 NPM（Node Package Manager）包。NPM 是另一种 JavaScript 客户端库包管理器。它用于 Node、AngularJS 和 Gulp 等库。

- gulpfile.js—Gulp 用于定义和配置自动化处理任务的 JavaScript 文件。Gulp 任务用于处理部署的客户端文件，例如压缩 JavaScript 或将 Sass 文件处理为 CSS。

- Startup.cs—这不是 .json 文件，而是与应用程序一起编译的实际类文件。话虽如此，该类文件用于通过代码定义各种配置元素。您使用 Startup.cs 来配置 ASP.NET 请求管道。这包括定义应用程序主机、配置应用程序服务（例如 MVC）、设置 URL 路由约定等。

鉴于如此多的配置文件都是以 JSON 编写的，因此您需要了解这种表示法的工作原理。在最基本的级别，您使用花括号 {} 定义对象。在括号内，您使用名称和值对（用冒号分隔）来定义该对象的属性，如 "name": "value"。这些属性中的每一个也可以定义遵循相同语义的另一个对象。每个属性之间用逗号分隔。以下显示了 JSON 表示法中客户对象的基本示例。请注意客户联系人对象内的 email 属性；其值由方括号 ([ ]) 包围的数组定义。

单击此处查看代码图像

```
{
  "customer": {
    "name": "Jane Smith",
    "id": 123456,
    "age": 38,
    "contact": {
      "street": "One Microsoft Way",
      "city": "Redmond",
      "state": "Washington",
      "postalCode": "98052",
      "email": [
        "jsmith@contoso.com",
        "jane@fabrikam.com"
      ]
    }
  }
}
```
