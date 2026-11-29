

### 图 2. 用于在 GEO-ELCA 中更改多边形属性的用户特定可视化

![](img/cb34da926220bc9a2225f5ac7bf373c8_326_0.png)

生成的污染地图可以通过多主题叠加进行可视化（图 2）。用户可以查看其他用户的规划场景。系统会记录单个用户的偏好，这些偏好可用作调解算法（例如，遗传算法）的输入，以解决土地利用选择中用户偏好之间的冲突，从而优化污染场景。

## 分布式映射服务

GEO-ELCA 提供带有专门可视化功能的地图表示，辅以动态图例渲染和符号操作。GEO-ELCA 的地图功能包括以下内容：

- 基于不同主题（例如，总氮、总 BOD 等）的污染潜力地图可视化
- 基于不同统计分类方案（等间距、标准差等）的同一数据的多种表示和可视化
- 自定义图例的用户指定色阶可视化
- 用于多个地理图层空间叠加的增强导航选项

图 2 显示了一个典型示例，用户在其中以图形方式选择一个多边形，并从弹出列表（右键单击后）中选择土地利用类别，以模拟“如果……会怎样”类型的污染场景。仿真模型将土地利用变化的结果作为污染潜力进行估算。例如，用户可以可视化所选多边形的总氮或总 BOD 等污染特征。用户（user-1）在数据库中所做的更改对其他用户（例如，user-2）完全不可见。user-2 可以选择并发独立执行类似操作，而不受 user-1 的影响。如果选择了不同的选项，仿真结果将不同。可视化和地图表示可以由用户本地自定义。在每种情况下，相应的图例和颜色渲染服务都会相应实现。

## GEO-ELCA 中的服务集成

GEO-ELCA 的主要功能为用户提供有意义的服务组合，以执行环境规划中用户决策后果的探索性分析和评估，并将结果与集体决策进行比较。该系统建立在符合 OGC 标准的连接器之上，该连接器支持访问 WMS 和 WPS。

### 图 3. GEO-ELCA 服务集成机制概览

![](img/cb34da926220bc9a2225f5ac7bf373c8_327_0.png)

客户端发送 WMS 请求（GetMap、GetCapabilities、GetFeatures）和 WPS 执行操作（changeLandUsageType）消息，这些消息采用 XML 编码并封装在 SOAP 1.1 消息中（见图 3）。SOAP 消息的构建使用客户端脚本（如 JavaScript、VBScript），也可以使用 AJAX 等高级功能（Sayar, Pierce, & Fox, 2006）。该系统建立在 ESRI 的 ArcIMS 之上，使用 ArcXML（空间对象的原生 XML 编码）在自定义中间件和 Web 映射服务器之间进行通信。Web 映射服务器提供的服务类似于 OGC 对 Web 地图服务（WMS）实现规范的要求。唯一的区别在于通信语言是 ArcXML，而 OGC 国际标准定义了更通用的 XML 格式。与客户端和 Web 服务器的通信在两个方向上都涉及 ArcXML，而 OGC 规定只有响应参数需要是 XML 文档，而请求参数可以是 Key Value Protocol（KVP）编码等格式——通常用于 HTTP GET 和 POST。应当注意的是，从 OGC 格式到 ArcXML 格式的请求和响应参数的双向映射非常简单，可以通过中间件解决方案实现。表 1 显示了 OGC WMS 操作的 ArcXML 等效项。

以下示例说明自定义中间件提供的服务如何使用 ArcXML 直接映射到符合 OGC WMS（和 WPS）标准所需的操作。我们的中间件实现的 WPS 提供的操作如下：

```
void changeLandUsageType(string:
userID, long: minX, long: minY,
long: maxX, long: maxY, int:
newLandUsageType)
```

该操作允许用户以图形方式更改底层 GIS 数据的土地类型。输入约定如下：

### 表 1. OGC Web 映射服务操作的 ArcXML 等效项

| OGC WMS 操作 | ArcXML 请求操作 |
|---|---|
| GetCapabilities | GET_SERVICE_INFO |
| GetMap | GET_IMAGE |
| GetFeatures | GET_FEATURES |

- userID - 用户标识符（用于对用户特定数据执行数据操作）
- minX, minY, maxX, maxY - 要更改土地类型的土地的边界坐标
- newLandType - 土地必须更改到的土地类型类的标识符

例如，土地利用更改的简单请求使用 KVP 编码进行编码

```
http://localhost/service?user=tester&minX=23.45&minY=24.34&maxX=45.67&maxY=67.8
OGC Compliant GET MAP Request
(Encoded using KVP Key-Value Pair and send using HTTP-GET)
http://localhost:8080/polyProject/switchUser?VERSION=1.1&REQUEST=GetMap&LAYERS=polygon&STYLES=None&SRS=&BBOX=418755.237974071,4569670.72466017,468691.884383251,4608998.2606327&WIDTH=786&HEIGHT=400&FORMAT=image/gif
```

在 GEO-ELCA 中，这根据发送到 Web 映射服务器的相应请求（采用 ArcXML）进行映射。发送到 Web 地图服务器（采用 ArcXML）的 GET_IMAGE 请求如下所示：

```
<?xml version="1.0"
encoding="UTF-8" ?>
<ARCXML version="1.1">
<REQUEST>
<GET_IMAGE>
<PROPERTIES>
<ENVELOPE minx="418755.237974071" miny="4569670.72466017" maxx="468691.884383251" maxy="4608998.2606327" />
<IMAGESIZE height="400" width="786" />
<LAYERS>
<LAYER name="polygon" id="0" />
</LAYERS>
<LEGEND title="Legend" font="Arial" width="170" height="300" autoextend="true" backgroundcolor="255,255,255" />
<PROPERTIES>
<LAYER type="acetate" name="theNorthArrow">
<OBJECT units="pixel">
<NORTHARROW type="4" size="15" coords="20 35" shadow="32,32" angle="0" antialiasing="True" />
</OBJECT>
</LAYER>
<LAYER type="acetate" name="theScaleBar">
<OBJECT units="pixel">
<SCALEBAR screenlength="157" coords="471 3" mode="geodesic" fontcolor="0,0,0" fontstyle="Regular" width="5" />
</OBJECT>
</LAYER>
</GET_IMAGE>
</REQUEST>
</ARCXML>
```

从地图服务器接收到的 GET_IMAGE 响应：

```
<?xml version="1.0"
encoding="UTF-8"?>
<ARCXML version="1.1">
<RESPONSE>
<IMAGE>
<ENVELOPE minx="405084.257055615" miny="4569670.72466017" maxx="482362.865301707" maxy="4608988.26066327" />
<OUTPUT url="http://maestro/output/poly_project_MAESTRO4722336.jpg" />
<LEGEND url="http://maestro/output/poly_project_MAESTRO47223363.jpg" />
</IMAGE>
</RESPONSE>
</ARCXML>
```

这将映射为符合 OGC 标准的 GET_MAP 响应。对有效 GetMap 请求的响应必须是所请求的地理参考信息图层的地图，采用所需样式，并具有指定的空间参考系、边界框、大小和格式。发送到 Web 地图服务器的每个 GET_IMAGE 请求都会返回生成文件的 URL，该文件具有唯一文件名。Web 地图服务器返回的图像 URL 符合预期的符合 OGC 标准的 GET_MAP 响应。

## 用于模型偏好的“虚拟”私有用户工作区

本节将探讨允许执行 WPS 操作并使用单个底层 GIS 数据集进行协作建模的数据库设计。为了为协作建模生成多用户配置文件，开发了一种关系模型，为每个用户提供“虚拟私有”（注：可以使用“virtually private”吗？）工作区。每个用户关联一个本地配置文件数据库，但实际上实际可视化是从单个数据集渲染的。GIS 图层包括 shapefile（一种常用于表示多边形要素中 GIS 数据的非拓扑数据结构）。每个多边形都有关联的面积、周长和土地利用类（由类 ID 表示，并以人类可读形式作为 Class Label 字段描述）。我们演示了协作建模的两个用例场景。在情况 I 中，用户执行涉及正常备份、替换、地图生成和数据恢复的默认服务（图 4）。在情况 II 中，用户指定土地变更操作，因此在备份后，用户的表会更新以反映土地变更请求，然后执行相同的替换、地图生成和恢复操作，类似于情况 I。序列如下。

1. 操作始于客户端发送到 Web 服务器的请求（图中未显示）。
2. 中间件接收请求，将主数据（仅备份所需数据量）备份到备份数据存储中。
3. 中间件随后使用用户特定数据更新空间图层。
4. 然后，中间件在将请求转换为 Web 地图服务器可理解的格式后，将地图请求转发到 Web 地图服务器。在 GEO-ELCA 中，ArcXML 是与 ArcIMS 通信的语言。
5. Web 地图服务器查询数据存储以检索生成地图所需的数据。
6. 返回的记录包含当前用户的数据。
7. 使用更新后的（当前用户的）数据生成地图图像，并将地图图像返回到中间件解决方案。

